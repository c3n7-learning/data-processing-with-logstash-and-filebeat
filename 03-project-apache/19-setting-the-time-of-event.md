# Setting the Time of Event

- Doesn't logstash already contain the time of event in `@timestamp`?
- Yes, but this contains when the input received the event

![time of event](media/19-1-input-time-of-event.webp)

- Maybe we want to set the time of event. Maybe we want the `@timestamp` to be more specific to our event, and not necessarily when logstash received the event

Our current parsed event looks like:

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
  "@timestamp": "2026-05-03T08:33:30.879499Z",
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

How we do this?

- We use a filter plugin called `date`
- It parses the date from a field, and uses that as the `@timestamp`
- Add the plugin as shown below:
  - This matches our `timestamp` fields's value: `"timestamp": "20/Aug/2017:13:22:22 +0200"`

```conf
date {
    match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
}
```

`pipeline.conf` now looks like:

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
    date {
        match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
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
[2026-05-03T11:43:03,587][INFO ][logstash.outputs.file][main][31432336eee3228309703895e3632a0f14c2b3590816ba1bc2ffbd39f07350a9] Opening file {:path=>"/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/access_2017_08_20.log"}
```

- You can watch for changes like this in another terminal:

```shell
tail -f bin/logstash-9.3.4/access_2017_08_20.log
```

We see:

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

> Note:  
> Please note that if the parsing of dates fails, logstash will add a tag named `_dateparsefailure`

We now no longer need the `timestamp` field. Let's remove it using the common option `remove_field`:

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
    date {
        match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z"]
        remove_field => ["timestamp"]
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

We see:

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

Later on we'll see how to remove the timestamp a different way without removing the source field
