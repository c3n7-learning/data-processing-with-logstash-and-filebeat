# Handling Multiline Events

## Pre-requisites

`ecs_compatibility` mode:

- in `bin/logstash-9.3.4/config/logstash.yml`:

```yaml
pipeline.ecs_compatibility: disabled
```

## Introduction

Error logs often span multiple lines. For example:

- A file with java's stack trace, say `java_errors.log`, can look like
- Save this to the `event-data` folder

```
Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 1)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)
	at com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)
	at com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)
	at com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)
	at com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)
	at com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)
	at com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)
	at com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)
	at com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)
	at com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)
	at com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)
	at hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
Caused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key
	at com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)
	... 14 more
Caused by: java.lang.IllegalArgumentException: Empty key
	at javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)
	at com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)
	... 15 more
```

- We need to tell Logstash which line is an event, so that not all lines are treated as events
- We can use the `multiline` codec for this
  - codecs can not be applied to conditions though

We have two options:

- Having an input plugin dedicated to each event
  - We'll use this
- Make use of the tag `multiline` that is added by the `multiline` coded

The config:

- We need to tell the `multiline` codec which lines do not account for an event using regex
  - in our case, we can filter out `tabs` and `Caused by`:
  - `pattern => "^(\s+|\t)|(Caused by:)"`
- Then we tell the codec to match this line either to the **next** line after the matches or the **previous** line before the matches
  - `what => "previous"`
  - If a line does not match the pattern, it will be treated as a new event
  - The codec then checks the next lines, and if they match the pattern, they belong to the previous event
  - Repeat

```conf
file {
    path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
    start_position => "beginning"

    codec => multiline {
        pattern => "^(\s+|\t)|(Caused by:)"
        what => "previous"
    }
}
```

Conditionals in output:

- We want to log these multiline events to `stdout`
- The rest can stay as is to `elasticsearch`

```conf
if [type] == "access" {
    elasticsearch {
        hosts => [ "http://127.0.0.1:9200" ]
        # index = "%{type}_%{+YYY.MM.dd}"
        document_type => "default"
        http_compression => true

        # Authentication
        user => "elastic"
        password => "S6FdxwKRBSjMsV=+E2rk"
    }
} else {
    stdout {
        codec => rubydebug
    }
}
```

Our full `pipeline.conf` config:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
        start_position => "beginning"
    }

    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
        start_position => "beginning"

        codec => multiline {
            pattern => "^(\s+|\t)|(Caused by:)"
            what => "previous"
        }
    }
}

filter {
    if [headers][request_path] =~ "error" or [path] =~ "errors" {
        mutate {
            replace => { type => "error" }
        }
    } else {
        mutate {
            replace => { type => "access" }
        }

        grok {
            match => {
                "message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'
            }
        }

        if "_grokparsefailure" in [tags] {
            # drop the event
            drop { }
        }

        useragent {
            source => "agent"
            target => "ua"
        }

        # Admin pages
        if [request] =~ /^\/admin\// {
            drop { }
        }

        # Static fields
        if [request] =~ /^\/js\//
            or [request] =~ /^\/css\//
            or [request] in [ "/robots.txt", "/favicon.ico" ] {
            drop { }
        }

        # Crawlers
        if [ua][device] == "Spider" {
            drop { }
        }

        mutate {
            convert => {
                "response" => "integer"
                "bytes" => "integer"
            }
        }

        date {
            match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
            remove_field => [ "timestamp" ]
            locale => "en-US"
        }

        geoip {
            source => "clientip"
        }
    }

    mutate {
        remove_field => [ "headers", "@version", "host" ]
    }
}

output {
    if [type] == "access" {
        elasticsearch {
            hosts => [ "http://127.0.0.1:9200" ]
            # index = "%{type}_%{+YYY.MM.dd}"
            document_type => "default"
            http_compression => true

            # Authentication
            user => "elastic"
            password => "S6FdxwKRBSjMsV=+E2rk"
        }
    } else {
        stdout {
            codec => rubydebug
        }
    }
}
```

Ensure the pipeline is running. If not, run:

- Start elasticsearch and kibana as well

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

No event is output to the terminal! Curious!

- Copy paste the error log to append to the file, but set the ID to 2

```
Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 2)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)
	at com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)
	at com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)
	at com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)
	at com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)
	at com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)
	at com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)
	at com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)
	at com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)
	at com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)
	at com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)
	at hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
Caused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key
	at com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)
	at com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)
	... 14 more
Caused by: java.lang.IllegalArgumentException: Empty key
	at javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)
	at com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)
	... 15 more
```

We see:

```
{
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log",
          "type" => "error",
    "@timestamp" => 2026-05-04T02:20:24.260466Z,
          "tags" => [
        [0] "multiline"
    ],
       "message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 1)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)\n\t... 15 more"
}
```

This is the first event!

- The multiline codec can't tell when the new event will come
- It thus waits for an event that does not match the pattern before closing off the current event
- We will always thus be behind with one event
- This might cause problems for error logs!

How to resolve this?

- `auto_flush_interval`: if a number of seconds elapse, we close off the current event.
- Thus if error logs take more than 5 seconds to stream in, just close off the current event.

Our `pipeline.conf`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
        start_position => "beginning"
    }

    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
        start_position => "beginning"

        codec => multiline {
            pattern => "^(\s+|\t)|(Caused by:)"
            what => "previous"
            auto_flush_interval => 5
        }
    }
}

filter {
    if [headers][request_path] =~ "error" or [path] =~ "errors" {
        mutate {
            replace => { type => "error" }
        }
    } else {
        mutate {
            replace => { type => "access" }
        }

        grok {
            match => {
                "message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'
            }
        }

        if "_grokparsefailure" in [tags] {
            # drop the event
            drop { }
        }

        useragent {
            source => "agent"
            target => "ua"
        }

        # Admin pages
        if [request] =~ /^\/admin\// {
            drop { }
        }

        # Static fields
        if [request] =~ /^\/js\//
            or [request] =~ /^\/css\//
            or [request] in [ "/robots.txt", "/favicon.ico" ] {
            drop { }
        }

        # Crawlers
        if [ua][device] == "Spider" {
            drop { }
        }

        mutate {
            convert => {
                "response" => "integer"
                "bytes" => "integer"
            }
        }

        date {
            match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
            remove_field => [ "timestamp" ]
            locale => "en-US"
        }

        geoip {
            source => "clientip"
        }
    }

    mutate {
        remove_field => [ "headers", "@version", "host" ]
    }
}

output {
    if [type] == "access" {
        elasticsearch {
            hosts => [ "http://127.0.0.1:9200" ]
            # index = "%{type}_%{+YYY.MM.dd}"
            document_type => "default"
            http_compression => true

            # Authentication
            user => "elastic"
            password => "S6FdxwKRBSjMsV=+E2rk"
        }
    } else {
        stdout {
            codec => rubydebug
        }
    }
}
```

Now, restart logstash

1. delete the `.sincedb files`

- `rm bin/logstash-9.3.4/data/plugins/inputs/file/.sincedb*`

2. Reset the `java_errors.log` to only have the first error
3. Start logstash

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Now after 5 seconds, we'll see the event!

```
{
       "message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 1)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)",
          "type" => "error",
    "@timestamp" => 2026-05-04T02:27:00.116757Z,
          "tags" => [
        [0] "multiline"
    ],
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
}
```

You can now add the second event, keep track of `stdout`:

- You'll see:

```
{
       "message" => "\t... 15 more",
          "type" => "error",
    "@timestamp" => 2026-05-04T02:28:57.793441Z,
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
}
{
       "message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 2)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)",
          "type" => "error",
    "@timestamp" => 2026-05-04T02:29:03.038344Z,
          "tags" => [
        [0] "multiline"
    ],
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
}
```

The last line of the previous event is output as a new event immediately after saving the file!

- The line is missing from the previous event
- The last line from the current event is missing as well
- Why?
  - The `multiline` codec holds on to the last line and flushes the buffer after 5 sec for the last line
  - For the second event, the `multiline` codec sees that the line its holding on to matches the pattern, but the next line doesn't, so it flushes the cache with the current line being processed as a new event, rince repeat.

Solution?

- Make sure the file always ends with a new line (`\n`)

Now, restart logstash

1. delete the `.sincedb files`

- `rm bin/logstash-9.3.4/data/plugins/inputs/file/.sincedb*`

2. Reset the `java_errors.log` to only have the first error. Ensure the last line is a new line (empty new line)
3. Start logstash

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

After 5 seconds we see:

- The `15 more` is included. Yay!

```
{
       "message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 1)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)\n\t... 15 more",
    "@timestamp" => 2026-05-04T02:34:14.609841Z,
          "type" => "error",
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log",
          "tags" => [
        [0] "multiline"
    ]
}
```

Add another stack trace. Ensure there's a new line at the end of the file:

- The stack trace is processed successfully a well!

Good to know:

- Also note that the `multiline` tag is added for each successfully event
- If the file encoding is not `utf-8`, you might have to set the `charset
