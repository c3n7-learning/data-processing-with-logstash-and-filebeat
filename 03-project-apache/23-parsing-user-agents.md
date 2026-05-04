# Parsing User Agens

- We are going to enrich the user-agent string
- If you've tried to parse it, you'd get headaches
- Trying to map out the browser, but others have solved this problem
  - The file for mapping out user-agents by logstash has **5000 lines**!!!
  - So, solving the problem is painful, let others take care of that

Let's add the `useragent` filter plugin

- By default, it adds a number of fields to the top of the parsed event
- We can specify the field we want using a name of our chooseing: `target => ua`

```conf
useragent {
    source => "agent"
}
```

How `pipeline.conf` looks like:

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

        useragent {
            source => "agent"
            target => "ua"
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

        geoip {
            source => "clientip"
            ecs_compatibility => disabled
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

> Note(learner):  
> I've just found that in previous lessons I mistyped
>
> - `"message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer} %{GREEDYDATA:agent}"'`
>
> Instead of
>
> - `"message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'`
>
> Oopsies!

Ensure the pipeline is running. If not, run:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Now test the pipeline using http:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`
- URL: `http://127.0.0.1:8090`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

We get:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "ua": {
    "os": { "name": "iOS", "version": "11.0", "full": "iOS 11.0" },
    "name": "Mobile Safari",
    "version": "11.0",
    "device": { "name": "iPhone" }
  },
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
  "geoip": {
    "latitude": 48.9012,
    "continent_code": "EU",
    "location": { "lon": 2.3072, "lat": 48.9012 },
    "longitude": 2.3072,
    "city_name": "Clichy",
    "timezone": "Europe/Paris",
    "ip": "159.8.124.187",
    "country_name": "France",
    "region_name": "Hauts-de-Seine",
    "region_code": "92",
    "country_code3": "FR",
    "country_code2": "FR"
  },
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": { "domain": "127.0.0.1", "path": "/", "port": 8090 },
  "ident": "-",
  "referrer": "https://example.com/products",
  "auth": "-",
  "verb": "GET",
  "agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1",
  "bytes": 12798,
  "host": { "ip": "127.0.0.1" },
  "type": "access"
}
```
