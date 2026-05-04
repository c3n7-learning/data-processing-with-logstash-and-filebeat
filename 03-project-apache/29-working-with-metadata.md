# Working with @metadata

The `@metadata` key:

- It's possible to add keys to a special object called `@metadata` and access the keys like normal keys.
- What makes `@metadata` special? It's not output to the final event.
- This makes it a good place to store temporary data.
  - Alternatively we could add fields and remove them later, but our config gets complicated

Let's add a timestamp

- We can store it in `@metadata`, then parse it.
- The raw timestamp won't end up in our output

How to:

- Move the timestamp to `@metadata -> timestamp`
  - `"%{CATALINA_DATESTAMP:[@metadata][timestamp]} %{LOGLEVEL:level} %{JAVACLASS:class}: (?<msg>.+?(?=(\r\n|\r|\n)))"`
- Add a date filter plugin

```conf
date {
    match => [ "[@metadata][timestamp]", "MMM dd, yyyy HH:mm:ss a" ]
    locale => "en-US"
}
```

- For debugging purposes, you might want to see the `@metadata` field:

```conf
stdout {
    codec => rubydebug {
        metadata => true
    }
}
```

Our `pipeline.conf` now looks like:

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
            pattern => "^%{CATALINA_DATESTAMP}"
            negate => true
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

        grok {
            match => { "message" => "%{CATALINA_DATESTAMP:[@metadata][timestamp]} %{LOGLEVEL:level} %{JAVACLASS:class}: (?<msg>.+?(?=(\r\n|\r|\n)))" }
        }

        date {
            match => [ "[@metadata][timestamp]", "MMM dd, yyyy HH:mm:ss a" ]
            locale => "en-US"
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
            codec => rubydebug {
                metadata => true
            }
        }
    }
}
```

Now, restart logstash

1. delete the `.sincedb files`

- `rm bin/logstash-9.3.4/data/plugins/inputs/file/.sincedb*`

2. Reset the `java_errors.log` to only have the first error. Ensure the last line is an empty new line
3. Start logstash

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

We'll see:

```
{
           "msg" => "Post Not Found (ID: 1)",
          "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log",
    "@timestamp" => 2017-09-09T03:14:31.000Z,
         "level" => "ERROR",
     "@metadata" => {
        "timestamp" => "Sep 9, 2017 6:14:31 AM",
             "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log",
             "host" => "Nvs-MacBook-Pro.local"
    },
       "message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 1)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)\n\t... 15 more",
          "type" => "error",
         "class" => "com.codingexplained.blog.service.PostServiceImpl",
          "tags" => [
        [0] "multiline"
    ]
}
```
