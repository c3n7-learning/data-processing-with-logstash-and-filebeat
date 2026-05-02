# Filtering Events

## Introduction

Reference:

- https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-mutate

Filter plugins

- These perform some kind of processing on events before handing them over to configured outputs
- We'll introduce new filters gradually as we need them.

## `Mutate` filter plugin

- Can perform actions such as `renaming`, `replacing`, `uppercasing`
- We'll convert data types as we will.
- Run the following in Postman with logstash up and running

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
  "amount": 10,
  "quantity": "2"
}
```

In output.txt, we'll see:

```json
{
  "url": { "port": 8090, "path": "/", "domain": "127.0.0.1" },
  "quantity": "2",
  "@timestamp": "2026-05-02T23:05:03.146511Z",
  "http": {
    "version": "HTTP/1.1",
    "request": { "body": { "bytes": "41" }, "mime_type": "application/json" },
    "method": "PUT"
  },
  "host": { "ip": "127.0.0.1" },
  "@version": "1",
  "amount": 10,
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "event": { "original": "{\n    \"amount\": 10,\n    \"quantity\": \"2\"\n}" }
}
```

- `"quantity": "2"`

### Let's fix the data type

Update `config/pipelines/pipeline.conf`:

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
        convert => { "quantity" => "integer" }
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

- Restart logstash, then send the same JSON again. You'll now see:

```json
{
  "quantity": 2,
  "@version": "1",
  "host": { "ip": "127.0.0.1" },
  "@timestamp": "2026-05-02T23:07:06.155968Z",
  "url": { "path": "/", "domain": "127.0.0.1", "port": 8090 },
  "event": { "original": "{\n    \"amount\": 10,\n    \"quantity\": \"2\"\n}" },
  "amount": 10,
  "http": {
    "request": { "mime_type": "application/json", "body": { "bytes": "41" } },
    "method": "PUT",
    "version": "HTTP/1.1"
  },
  "user_agent": { "original": "PostmanRuntime/7.53.0" }
}
```

- The value now matches what we would expect, `"quantity"` is now an integer.

Other data types we can convert to are:

- float, array, integer, string

Why does this matter?

- Maybe your output destination really cares about the data type
- That said, Logstash is very optimistic, it will simply cast a value to a number without throwing an error
  - e.g. if we send "Hello World", Logstash will simply output `0`
  - so don't rely on data types to throw exceptions incase the data type does not match
