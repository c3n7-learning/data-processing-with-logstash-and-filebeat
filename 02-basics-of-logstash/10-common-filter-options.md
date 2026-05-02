# Common Filter Options

- Logstash contains so-called _common options_
- These can be used with all filter plugins, hence their name:

| Option       | Purpose                                   |
| ------------ | ----------------------------------------- |
| add_field    | Adds one or more fields to the event      |
| remove_field | Removes one or more fields from the event |
| add_tag      | Adds one or more tags to the event        |
| remove_tag   | Removes one or more tags from the event   |

Let's try out `remove_field`

- Update `config/pipelines/pipeline.conf`:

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

filter {
    mutate {
        remove_field => [ "host" ]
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

Postman:

```json
{
  "amount": 15,
  "quantity": 11
}
```

Output.txt:

- `host` is no longer part of the output

```json
{
  "amount": 15,
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "url": { "path": "/", "port": 8090, "domain": "127.0.0.1" },
  "@timestamp": "2026-05-02T23:17:48.411630Z",
  "quantity": 11,
  "event": { "original": "{\n    \"amount\": 15,\n    \"quantity\": 11\n}" },
  "http": {
    "request": { "body": { "bytes": "40" }, "mime_type": "application/json" },
    "version": "HTTP/1.1",
    "method": "PUT"
  },
  "@version": "1"
}
```
