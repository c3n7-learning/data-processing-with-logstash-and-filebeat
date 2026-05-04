# Working with conditional statements

Reference

- https://www.elastic.co/docs/reference/logstash/glob-support

Introduction

- We want to work with both error and access logs
- We want to dynamically determine the `type`
- We could check the `file name` and `request path`

## `http` input plugin

Our `pipeline.conf` will now look like:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
        start_position => "beginning"
    }

    http {
        host => "127.0.0.1"
        port => 8090
    }
}

filter {
    if [url][path] =~ "error" {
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
            ecs_compatibility => disabled
        }

        mutate {
            convert => {
                "response" => "integer"
                "bytes" => "integer"
            }
        }

        date {
            match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
            remove_field => ["timestamp"]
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

The output:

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
  "@timestamp": "2017-08-20T11:22:22.000Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": { "domain": "127.0.0.1", "path": "/error", "port": 8090 },
  "ident": "-",
  "referrer": "https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f",
  "auth": "-",
  "verb": "GET",
  "agent": "Safari/604.1",
  "bytes": 12798,
  "host": { "ip": "127.0.0.1" },
  "type": "access"
}
```

- We can see that the event `type` was set to access

Let's see if errors are processed as such:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`
- URL: `http://127.0.0.1:8090/error`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

The output:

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
  "@timestamp": "2026-05-03T11:29:32.252920Z",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": { "domain": "127.0.0.1", "path": "/error", "port": 8090 },
  "host": { "ip": "127.0.0.1" },
  "type": "error"
}
```

## `file` input plugin

- Let's watch wildcard files
- Glob patterns would work wonders for this
- https://www.elastic.co/docs/reference/logstash/glob-support

```
/path/to*.log
/path/to/**/*.log
/path/to/{nginx,apache}/*.log
```

- In our input plugin, we want to watch `apache_*.log` files

```conf
file {
    path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
    start_position => "beginning"
}
```

- In the filter plugin, account for this file path as well

```
if [url][path] =~ "error" or [path] =~ "errors" {
}
```

- Let's also handle scenarios when the grok pattern doesn't match
- This hopefully might not happen, but if it does, we'll see the `_grokparsefailure` tag.
  - Kinda similary to `_jsonparsefailure`

```conf
if "_grokparsefailure" in [tags] {
    # drop the event
    drop { }
}
```

`pipeline.conf`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
        start_position => "beginning"
    }

    http {
        host => "127.0.0.1"
        port => 8090
    }
}

filter {
    if [url][path] =~ "error" or [path] =~ "errors" {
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
            ecs_compatibility => disabled
        }

        if "_grokparsefailure" in [tags] {
            # drop the event
            drop { }
        }

        mutate {
            convert => {
                "response" => "integer"
                "bytes" => "integer"
            }
        }

        date {
            match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
            remove_field => ["timestamp"]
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

To test that it works, update the match to look like:

- `"message" => 'test %{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer} %{GREEDYDATA:agent}"'`

Let's see if events are dropped:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`
- URL: `http://127.0.0.1:8090`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

We won't see any output in `stdout`. The `drop` plugin silently drops the event.

## Lecture summary

- Conditional statements can be as complex as you wish
