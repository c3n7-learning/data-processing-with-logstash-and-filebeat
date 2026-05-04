# Finishing the Grok Pattern

- Parsing APACHE logs is already a solved problem, if you are using the defaults:
- Open: https://github.com/logstash-plugins/logstash-patterns-core/blob/main/patterns/ecs-v1/httpd
- Here we see `HTTPD_COMMONLOG` and `HTTPD_COMBINEDLOG`
- The difference is the combined log includes the `referrer` and `user agent` http headers. We'll be using this

```
# Log formats
HTTPD_COMMONLOG %{IPORHOST:[source][address]} (?:-|%{HTTPDUSER:[apache][access][user][identity]}) (?:-|%{HTTPDUSER:[user][name]}) \[%{HTTPDATE:timestamp}\] "(?:%{WORD:[http][request][method]} %{NOTSPACE:[url][original]}(?: HTTP/%{NUMBER:[http][version]})?|%{DATA})" (?:-|%{INT:[http][response][status_code]:int}) (?:-|%{INT:[http][response][body][bytes]:int})
# :long - %{INT:[http][response][body][bytes]:int}
HTTPD_COMBINEDLOG %{HTTPD_COMMONLOG} "(?:-|%{DATA:[http][request][referrer]})" "(?:-|%{DATA:[user_agent][original]})"
```

Update `pipeline.conf`:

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
    grok {
        match => {
            "message" => "%{HTTPD_COMBINEDLOG}"
        }
    }
}

output {
    stdout {
        codec => rubydebug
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

```json
{
  "http": {
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain",
      "method": "GET",
      "referrer": "https://example.com/products"
    },
    "response": {
      "body": {
        "bytes": 12798
      },
      "status_code": 200
    },
    "method": "PUT",
    "version": "HTTP/1.1"
  },
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "user_agent": {
    "original": [
      "PostmanRuntime/7.53.0",
      "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
    ]
  },
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "host": {
    "ip": "127.0.0.1"
  },
  "url": {
    "domain": "127.0.0.1",
    "original": "/products/view/123",
    "port": 8090,
    "path": "/"
  },
  "source": {
    "address": "159.8.124.187"
  },
  "@timestamp": "2026-05-03T07:30:37.537615Z",
  "@version": "1",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  }
}
```

### Deviation between current state and course

Instructor says we can see that

- For us, The request was parsed correctly
- The instructor sees that `agent` and `referrer` are escaped, but this is not the case for us
- This is because for the instructor, `COMBINED_LOG` looks as follows:
  - Reference: https://github.com/logstash-plugins/logstash-patterns-core/blob/main/patterns/legacy/httpd

```
# Log formats
HTTPD_COMMONLOG %{IPORHOST:clientip} %{HTTPDUSER:ident} %{HTTPDUSER:auth} \[%{HTTPDATE:timestamp}\] "(?:%{WORD:verb} %{NOTSPACE:request}(?: HTTP/%{NUMBER:httpversion})?|%{DATA:rawrequest})" (?:-|%{NUMBER:response}) (?:-|%{NUMBER:bytes})
HTTPD_COMBINEDLOG %{HTTPD_COMMONLOG} %{QS:referrer} %{QS:agent}
```

To replicate the instructor's challenge, update `pipeline.conf` to look like:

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
    grok {
        match => {
            "message" => "%{HTTPD_COMBINEDLOG}"
        }
        ecs_compatibility => disabled
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

- Resulting in this `rubydebug` (json formatted for markdown)

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain"
    }
  },
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "response": "200",
  "@timestamp": "2026-05-03T08:08:01.195451Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": {
    "domain": "127.0.0.1",
    "path": "/",
    "port": 8090
  },
  "ident": "-",
  "referrer": "\"https://example.com/products\"",
  "auth": "-",
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "verb": "GET",
  "agent": "\"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "bytes": "12798",
  "host": {
    "ip": "127.0.0.1"
  }
}
```

### Using the mutate filter

Use mutate to remove the escaped quotes:

- We use the `gsub` mutate plugin
- We want to replace fields in the `agent` and `referrer` fields:

```conf
gsub => [
    # field, find, replace
    "agent", '"', "",
    "referrer", '"', ""
]
```

Update `pipeline.conf` to looks like:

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
    grok {
        match => {
            "message" => "%{HTTPD_COMMONLOG} %{QS:referrer} %{QS:agent}"
        }
        ecs_compatibility => disabled
    }
    mutate {
        gsub => [
            # field, find, replace
            "agent", '"', "",
            "referrer", '"', ""
        ]
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

- It is important that the `mutate` plugin comes after the `grok` plugin. This is because plugins are processed in the order in which they are specified.

Now test the pipeline using http:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

Now we see:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain"
    }
  },
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "response": "200",
  "@timestamp": "2026-05-03T08:05:25.494973Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": {
    "domain": "127.0.0.1",
    "path": "/",
    "port": 8090
  },
  "ident": "-",
  "referrer": "https://example.com/products",
  "auth": "-",
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "verb": "GET",
  "agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1",
  "bytes": "12798",
  "host": {
    "ip": "127.0.0.1"
  }
}
```

### Another Approach

- We could build our own pattern, by copying the pattern and adjusting it
- Remove the "mutate" plugin
- Use a `GREEDYDATA` syntax
  - This matches **anything**
  - In our case, it matches anything as long as it is in between quotation marks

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
    grok {
        match => {
            "message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'
        }
        ecs_compatibility => disabled
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

We get the same output as before:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain"
    }
  },
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "response": "200",
  "@timestamp": "2026-05-03T08:06:18.685479Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": {
    "domain": "127.0.0.1",
    "path": "/",
    "port": 8090
  },
  "ident": "-",
  "referrer": "https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f",
  "auth": "-",
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "verb": "GET",
  "agent": "Safari/604.1",
  "bytes": "12798",
  "host": {
    "ip": "127.0.0.1"
  }
}
```

- Now we see that `bytes` is an string, let's fix that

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
}
```

Run the HTTP request again, and we'll see:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain"
    }
  },
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "response": 200,
  "@timestamp": "2026-05-03T08:10:57.904884Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": {
    "domain": "127.0.0.1",
    "path": "/",
    "port": 8090
  },
  "ident": "-",
  "referrer": "https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f",
  "auth": "-",
  "timestamp": "20/Aug/2017:13:22:22 +0200",
  "verb": "GET",
  "agent": "Safari/604.1",
  "bytes": 12798,
  "host": {
    "ip": "127.0.0.1"
  }
}
```
