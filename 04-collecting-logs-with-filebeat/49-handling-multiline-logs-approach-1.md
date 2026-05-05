# Handling multiline logs - approach #1

- We're going to parse the java stack trace within filebeat
- It's going to look somewhat similar to what we have worked with before

We have a problem though

- We already have a pipeline with apache/errors
- Adding to it will make the pipeline more complicated than it already is.
- Also, apache error/access logs have nothing to do with java stack traces
- What option shall we use?

Copy over `java_errors.log` to look like:

- Remember the new line at the end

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
Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 3)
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

## Multi-pipeline (single logstash) Multi-filebeat approach

### Logstash

Create a file `bin/logstash-9.3.4/config/pipelines/java-errors.conf`

```conf
input {
    beats {
        port => 5045
        host => "0.0.0.0"
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

Add this pipeline to `bin/logstash-9.3.4/config/pipelines.yml`:

```yaml
- pipeline.id: java_logs
  path.config: "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/java-errors.conf"
```

### Filebeat

Extract a fresh installation of filebeat

```shell
$ mkdir filebeat-9.3.4-java
$ tar -xzvf filebeat-9.3.4-darwin-aarch64.tar.gz -C filebeat-9.3.4-java --strip-components=1
```

Disable elasticsearch filebeat module:

- Comment it out

```yaml
# output.elasticsearch:
#   # Array of hosts to connect to.
#   hosts: ["localhost:9200"]

#   # Performance preset - one of "balanced", "throughput", "scale",
#   # "latency", or "custom".
#   preset: balanced
```

Enable logstash output filebeat plugin:

- Use port `5045`

```yaml
output.logstash:
  # The Logstash hosts
  hosts: ["localhost:5045"]
```

Update `filebeat.inputs` to enable reading log files, and specify the port:

```yaml
filebeat.inputs:
  # Each - is an input. Most options can be set at the input level, so
  # you can use different inputs for various configurations.
  # Below are the input-specific configurations.

  # filestream is an input for collecting log messages from files.
  - type: filestream

    # Unique ID among all inputs, an ID is required.
    id: my-filestream-id

    # Change to true to enable this input configuration.
    enabled: true

    # Paths that should be crawled and fetched. Glob based paths.
    paths:
      - /Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log
```

Multiline:

- In `bin/filebeat-9.3.4-java/filebeat.reference.yml`, you'll see:

```yaml
#### Multiline options

# Multiline can be used for log messages spanning multiple lines. This is common
# for Java Stack Traces or C-Line Continuation

#parsers:
#- multiline:
#type: pattern
# The regexp Pattern that has to be matched. The example pattern matches all lines starting with [
#pattern: ^\[

# Defines if the pattern set under the pattern setting should be negated or not. Default is false.
#negate: false

# Match can be set to "after" or "before". It is used to define if lines should be appended to a pattern
# that was (not) matched before or after or as long as a pattern is not matched based on negate.
# Note: After is the equivalent to previous and before is the equivalent to next in Logstash
#match: after

# The maximum number of lines that are combined into one event.
# In case there are more than max_lines the additional lines are discarded.
# Default is 500
#max_lines: 500

# After the defined timeout, a multiline event is sent even if no new pattern was found to start a new event
# Default is 5s.
#timeout: 5s

# Do not add new line character when concatenating lines.
#skip_newline: false
```

- You'll see that it pretty much matches what we saw before when working with logstash. Update `filebeat.yml`

```yaml
parsers:
  - multiline:
      type: pattern
      # The regexp Pattern that has to be matched. The example pattern matches all lines starting with [
      pattern: '^(\s+|\t)|(Caused by:)'

      # Defines if the pattern set under the pattern setting should be negated or not. Default is false.
      negate: false

      # Match can be set to "after" or "before". It is used to define if lines should be appended to a pattern
      # that was (not) matched before or after or as long as a pattern is not matched based on negate.
      # Note: After is the equivalent to previous and before is the equivalent to next in Logstash
      match: after
```

- `multiline.match`: https://www.elastic.co/docs/reference/beats/filebeat/multiline-examples

![multiline.match](media/49-1-multiline-match.webp)

### Let's test it

- Start logstash

```shell
bin/logstash --config.reload.automatic
```

- Start filebeat (the new one)

```shell
$ cd filebeat-9.3.4-java
$ ./filebeat -e
```

In logstash's `stdout`, you'll see

```
"message" => "Sep 9, 2017 6:14:31 AM ERROR com.codingexplained.blog.service.PostServiceImpl: Post Not Found (ID: 3)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:71)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:55)\n\tat com.amaz
onaws.auth.QueryStringSigner.sign(QueryStringSigner.java:83)\n\tat com.amazonaws.auth.QueryStringSigner.sign(QueryStringSigner.java:46)\n\tat com.amazonaws.http.AmazonHttpClient.executeHelper(AmazonHttpClient.java:238)\n\tat com.amazonaws.http.AmazonHttpClient.execute(AmazonHttpClient.java:170)\n\tat com.amazonaws.s
ervices.sqs.AmazonSQSClient.invoke(AmazonSQSClient.java:776)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:564)\n\tat com.amazonaws.services.sqs.AmazonSQSClient.listQueues(AmazonSQSClient.java:732)\n\tat com.base2services.jenkins.SqsProfile.createQueue(SqsProfile.java:72)\n\tat com
.base2services.jenkins.SqsProfile.getQueueUrl(SqsProfile.java:62)\n\tat com.base2services.jenkins.SqsQueueHandler.doRun(SqsQueueHandler.java:37)\n\tat hudson.triggers.SafeTimerTask.run(SafeTimerTask.java:54)\n\tat java.util.TimerThread.mainLoop(Timer.java:555)\n\tat java.util.TimerThread.run(Timer.java:505)\nCaused by: com.amazonaws.AmazonClientException: Unable to calculate a request signature: Empty key\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:90)\n\tat com.amazonaws.auth.AbstractAWSSigner.signAndBase64Encode(AbstractAWSSigner.java:68)\n\t... 14 more\nCaused by: java.lang.IllegalArgumentException: Empty key\n\tat javax.crypto.spec.SecretKeySpec.<init>(SecretKeySpec.java:96)\n\tat com.amazonaws.auth.AbstractAWSSigner.sign(AbstractAWSSigner.java:87)\n\t... 15 more"
```
