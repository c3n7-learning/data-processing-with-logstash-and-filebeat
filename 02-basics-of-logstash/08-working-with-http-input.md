# Working with HTTP input

- There are plugins for working with TCP and UDP, but we'll focus on HTTP

Update `config/pipelines/pipeline.conf`:

- We will add the HTTP plugin. When the `{ }` hash is left blank, the defaults are used. i.e. listening on localhost:8080
- http automatically applies the JSON codec implicitly

```conf
input {
    stdin {
        codec => json
    }

    http {
        host => "127.0.0.1"
        port => 8090
    }
}

output {
    stdout {
        codec => rubydebug
    }

    file {
        path => "output.txt"
    }
}
```

Start up logstash:

```shell
bin/logstash -f config/pipelines/pipeline.conf
```

- You can watch for changes like this in another terminal:

```shell
tail -f bin/logstash-9.3.4/output.txt
```

## Testing with PostMan

- VERB: `PUT`
- Request url: `http://127.0.0.1:8090`
- Headers:
  - `Content-Type`: 'application/json'
- Body:
  ```json
  {
    "amount": 30,
    "quantity": 12
  }
  ```
- Hit enter, you'll see the response `ok`

Output.txt now contains:

```ndjson
{"quantity":2,"host":{"hostname":"Nvs-MacBook-Pro.local"},"event":{"original":"{ \"amount\": 10, \"quantity\": 2 }\n"},"amount":10,"@version":"1","@timestamp":"2026-05-02T22:42:05.223715Z"}
{"quantity":1,"host":{"hostname":"Nvs-MacBook-Pro.local"},"event":{"original":"{ \"amount\": 10, \"quantity\": 1 }\n"},"amount":10,"@version":"1","@timestamp":"2026-05-02T22:44:17.024647Z"}
{"url":{"port":8090,"path":"/","domain":"127.0.0.1"},"quantity":12,"@timestamp":"2026-05-02T22:52:59.035050Z","http":{"version":"HTTP/1.1","request":{"body":{"bytes":"40"},"mime_type":"application/json"},"method":"PUT"},"host":{"ip":"127.0.0.1"},"@version":"1","amount":30,"user_agent":{"original":"PostmanRuntime/7.53.0"},"event":{"original":"{\n    \"amount\": 30,\n    \"quantity\": 12\n}"}}
```

In detail, the new event looks like:

```json
{
  "url": { "port": 8090, "path": "/", "domain": "127.0.0.1" },
  "quantity": 12,
  "@timestamp": "2026-05-02T22:52:59.035050Z",
  "http": {
    "version": "HTTP/1.1",
    "request": { "body": { "bytes": "40" }, "mime_type": "application/json" },
    "method": "PUT"
  },
  "host": { "ip": "127.0.0.1" },
  "@version": "1",
  "amount": 30,
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "event": { "original": "{\n    \"amount\": 30,\n    \"quantity\": 12\n}" }
}
```

- The request path doesn't make a difference for logstash, but we could have the paths being different to suite different needs should we wish so.
- HTTP accepts multi-line JSON without a sweat

## Using cURL

```shell
curl -XPUT -H "Content-Type: application/json" -d '{ "amount": 7, "quantity": 3 }' http://localhost:8090
```

- This new event is added to stdout and `output.txt`:

```json
{
  "url": { "port": 8090, "path": "/", "domain": "localhost" },
  "quantity": 3,
  "@timestamp": "2026-05-02T22:56:37.586336Z",
  "http": {
    "version": "HTTP/1.1",
    "request": { "body": { "bytes": "30" }, "mime_type": "application/json" },
    "method": "PUT"
  },
  "host": { "ip": "127.0.0.1" },
  "@version": "1",
  "amount": 7,
  "user_agent": { "original": "curl/8.7.1" },
  "event": { "original": "{ \"amount\": 7, \"quantity\": 3 }" }
}
```
