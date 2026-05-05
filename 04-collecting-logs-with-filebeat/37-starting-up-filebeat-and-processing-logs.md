# Starting Up Filebeat and Processing Logs

To start filebeat:

- You can do so with `./filebeat` alone
- We'll add the `-e` flag though so it can send error logs to `stdout` instead of file alone

```shell
./filebeat -e
```

You should see that connection to `5044` was successful:

```
"log.level":"info","@timestamp":"2026-05-04T10:00:36.512+0300","log.logger":"publisher_pipeline_output","log.origin":{"function":"github.com/elastic/beats/v7/libbeat/publisher/pipeline.(*netClientWorker).run","file.name":"pipeline/client_worker.go","file.line":138},"message":"Connecting to backoff(async(tcp://localhost:5044))","service.name":"filebeat","ecs.version":"1.6.0"}
{"log.level":"info","@timestamp":"2026-05-04T10:00:36.512+0300","log.logger":"publisher_pipeline_output","log.origin":{"function":"github.com/elastic/beats/v7/libbeat/publisher/pipeline.(*netClientWorker).run","file.name":"pipeline/client_worker.go","file.line":146},"message":"Connection to backoff(async(tcp://localhost:5044)) established","service.name":"filebeat","ecs.version":"1.6.0"}
```

You can also see that the access log file is being watched:

```
{"log.level":"info","@timestamp":"2026-05-04T10:00:23.523+0300","log.logger":"input.harvester","log.origin":{"function":"github.com/elastic/beats/v7/filebeat/input/log.(*Harvester).Run","file.name":"log/harvester.go","file.line":313},"message":"Harvester started for paths: [/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log]","service.name":"filebeat","input_id":"00f590ff-a2d2-40d5-908c-1fe3b0d1fb2e","source_file":"/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log","state_id":"native::107169542-16777232","finished":false,"os_id":"107169542-16777232-114212857-249513901","harvester_id":"7d444779-ccfa-4816-b326-13e057846acc","ecs.version":"1.6.0"}
```

From logstash, we see output such as:

```json
{
  "agent": {
    "name": "Nvs-MacBook-Pro.local",
    "id": "6875b821-da8a-4c7a-bbd4-c92605eb8977",
    "ephemeral_id": "ac615aeb-6bdd-4c71-a07c-12c2823de02b",
    "type": "filebeat",
    "version": "9.3.4"
  },
  "log": {
    "file": {
      "path": "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
    },
    "offset": 6679
  },
  "@metadata": {
    "pipeline": "filebeat-9.3.4-apache-access-pipeline",
    "version": "9.3.4",
    "ip_address": "0:0:0:0:0:0:0:1",
    "beat": "filebeat",
    "type": "_doc"
  },
  "fileset": {
    "name": "access"
  },
  "message": "216.243.171.38 - - [20/Sep/2017:19:11:52 +0200] \"GET /products/view/123 HTTP/1.1\" 200 12798 \"https://codingexplained.com/products\" \"Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)\"",
  "tags": ["beats_input_codec_plain_applied"],
  "input": {
    "type": "log"
  },
  "@timestamp": "2026-05-04T07:00:26.510Z",
  "ecs": {
    "version": "1.12.0"
  },
  "service": {
    "type": "apache"
  },
  "host": {
    "hostname": "Nvs-MacBook-Pro.local",
    "os": {
      "build": "25D2128",
      "kernel": "25.3.0",
      "name": "macOS",
      "family": "darwin",
      "type": "macos",
      "version": "26.3.1",
      "platform": "darwin"
    },
    "ip": [
      "fe80::1ce9:8f75:b699:d5e2",
      "192.168.0.101",
      "fe80::78fb:74ff:fe5b:1cec",
      "fe80::78fb:74ff:fe5b:1cec",
      "fe80::267a:a21e:8e19:f766",
      "fe80::6b13:4a85:4541:1d4e",
      "fe80::c60a:6cf9:324d:22a6",
      "fe80::ce81:b1c:bd2c:69e"
    ],
    "name": "nvs-macbook-pro.local",
    "id": "D3CF33C7-C627-59EB-AC6A-B01FB5F5BDA3",
    "mac": [
      "36-93-45-D1-86-80",
      "36-93-45-D1-86-84",
      "36-93-45-D1-86-88",
      "52-CE-44-AD-F2-9B",
      "52-CE-44-AD-F2-9C",
      "52-CE-44-AD-F2-9D",
      "52-CE-44-AD-F2-BB",
      "52-CE-44-AD-F2-BC",
      "52-CE-44-AD-F2-BD",
      "6C-1F-F7-5C-92-69",
      "6E-22-D7-44-30-EA",
      "76-E2-F7-B4-D9-61",
      "7A-FB-74-5B-1C-EC"
    ],
    "architecture": "arm64"
  },
  "@version": "1",
  "event": {
    "module": "apache",
    "dataset": "apache.access"
  }
}
```

- Under `@metadata`, you see

```json
{
  "@metadata": {
    "pipeline": "filebeat-9.3.4-apache-access-pipeline",
    "version": "9.3.4",
    "ip_address": "0:0:0:0:0:0:0:1",
    "beat": "filebeat",
    "type": "_doc"
  }
}
```

- We also the `log.file.path`:
  - ideally don't use these fields to do any filtering
  - this is because this leads to tight-coupling between `logstash` and `filebeat`, leading to bad codependency
  - The details might change between versions and such

```json
{
  "log": {
    "file": {
      "path": "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
    },
    "offset": 6679
  }
}
```

- Use `tags` field instead:

```json
{
  "tags": ["beats_input_codec_plain_applied"]
}
```

- Something else you can use for filtering is `event.module`
  - Contains information about the Filebeat module that sent the event

```json
{
  "event": {
    "module": "apache",
    "dataset": "apache.access"
  }
}
```

- We also `fielset.name`:
  - Contains what you can think of as the sub-module

```
{
  "fileset": {
    "name": "access"
  },
}
```

Suppose if we we're to process both `access` and `error` logs

- We could have two pipelines
- Alternatively, we could use these fields to check which kind of event we are dealing with
- If you don't need a filter, you can remove the field using `mutate` filter

Next, let's see how to use Elasticsearch

## Key takeaways

- Specify the `-e` flag at startup to output errors to `stderr`
- Filebeat monitors files with harvesters (more on that later)
- Filebeat adds a number of fields to Logstash events
- The "tags" option is sometimes useful for filtering
