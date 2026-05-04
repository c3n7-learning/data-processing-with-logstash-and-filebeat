# Formatting Dates

- We want the current date to be part of the file name
- The date format must be in the `joda` time format:
  - https://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html

Base syntax:

```
%{+DATE_FORMAT}
```

Example of date format (joda):

```
%{+yyyy-MM-dd}
```

Update `pipeline.conf`

- `path => "%{type}_%{+yyyy_MM_dd}.log"`
- Which date are we formatting? the date saved in `@timestamp`, which is the event's timestamp

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
        start_position => "beginning"
        type => "access"
    }

    http {
        host => "127.0.0.1"
        port => 8090
        type => "access"
    }
}

filter {
    grok {
        match => {
            "message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'
        }
        ecs_compatibility => disabled
    }
    mutate {
        convert => {
            "response" => "integer"
            "bytes" => "integer"
        }
    }
}

output {
    stdout {
        codec => rubydebug
    }

    file {
        path => "%{type}_%{+yyyy_MM_dd}.log"
    }
}
```

Ensure the new pipeline is running. If not, run:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Now test the pipeline using http:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

In `stdout`, we'll see:

```
[2026-05-03T11:33:31,008][INFO ][logstash.outputs.file][main][9d5a5f5d09ca05d5a2e9f5edc071241a03748c6ffaf0a246cc5f26c8a5491a72] Opening file {:path=>"/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/access_2026_05_03.log"}
```

- You can watch for changes like this in another terminal:

```shell
tail -f bin/logstash-9.3.4/access_2026_05_03.log
```

## Lastly

- Since the events we process already come from a file, it doesn't make much sense to write to file
  - Could make sense for some use cases though
- We can do the same to other outputs as well, e.g. when outputting to ES
