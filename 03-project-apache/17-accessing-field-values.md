# Accessing field values

- Can be utilized in conditional values and more
- Below are different ways to reference fields

![field value](media/16-1-field-value.md.webp)

## Hands-On

Update `pipeline.conf`

- We'll output to file
- We want the filename to contain the type of the file name (access or error)
- The `type` is mainly used to conditionally add filter plugins
  - Adds a type of our choice to events
  - We add this to the `input` and `http` plugin: `type => "access"`
  - To access the field, we use: `%{fieldName}`
  - Now we can access it in the `file` plugin
    - `%{type}.log`

`pipeline.conf` should now look like:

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
        path => "%{type}.log"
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
[2026-05-03T11:18:29,083][INFO ][logstash.outputs.file][main][8918e88d70aa0adad8ad3e8472b1a97a00ade359d339500f77b5716d878e9191] Opening file {:path=>"/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/access.log"}
```

- You can watch for changes like this in another terminal:

```shell
tail -f bin/logstash-9.3.4/access.log
```

Output:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": { "body": { "bytes": "252" }, "mime_type": "text/plain" }
  },
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "response": 200,
  "@timestamp": "2026-05-03T08:18:28.910524Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": { "domain": "127.0.0.1", "path": "/", "port": 8090 },
  "ident": "-",
  "referrer": "https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f",
  "auth": "-",
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "verb": "GET",
  "agent": "Safari/604.1",
  "bytes": 12798,
  "host": { "ip": "127.0.0.1" },
  "type": "access"
}
```
