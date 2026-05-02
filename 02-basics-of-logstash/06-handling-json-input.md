# Handling JSON Input

How to handle incoming JSON and not just arbitrary text.

Start Logstash with our current stdin/stdout config and let's see what happens:

```shell
bin/logstash -f config/pipelines/pipeline.conf
```

- Type the following: `{ "amount": 10, "quantity": 2 }`

```
[2026-05-03T01:27:19,982][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
{ "amount": 10, "quantity": 2 }
{
       "message" => "{ \"amount\": 10, \"quantity\": 2 }",
         "event" => {
        "original" => "{ \"amount\": 10, \"quantity\": 2 }"
    },
    "@timestamp" => 2026-05-02T22:27:23.564338Z,
      "@version" => "1",
          "host" => {
        "hostname" => "Nvs-MacBook-Pro.local"
    }
}
```

- Notice how our JSON is just an escaped string

How do we fix this? using a codec

- Add a codec for our input
- Update: `config/pipelines/pipeline.conf`:

```conf
input {
    stdin {
        codec => json
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

Then restart logstash and try the json again

```
[2026-05-03T01:29:25,523][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
{ "amount": 10, "quantity": 2 }
{
    "event" => {
        "original" => "{ \"amount\": 10, \"quantity\": 2 }\n"
    },
    "quantity" => 2,
    "@timestamp" => 2026-05-02T22:29:36.606280Z,
    "@version" => "1",
    "host" => {
      "hostname" => "Nvs-MacBook-Pro.local"
    },
    "amount" => 10
}
```

- The fields from the JSON have been added to the output
- This is nice, we can now manipulate them as we wish.

If we type in an array of objects, Logstash will add an event for each object:
`[ { "name": "order1" }, { "name": "order2" } ]`

- We get:

```
[ { "name": "order1" }, { "name": "order2" } ]
{
  "event" => {
    "original" => "[ { \"name\": \"order1\" }, { \"name\": \"order2\" } ]\n"
  },
  "name" => "order1",
  "@version" => "1",
  "@timestamp" => 2026-05-02T22:32:00.687114Z,
    "host" => {
    "hostname" => "Nvs-MacBook-Pro.local"
  }
}
{
  "event" => {
    "original" => "[ { \"name\": \"order1\" }, { \"name\": \"order2\" } ]\n"
  },
  "name" => "order2",
  "@version" => "1",
  "@timestamp" => 2026-05-02T22:32:00.687160Z,
  "host" => {
    "hostname" => "Nvs-MacBook-Pro.local"
  }
}
```

What if we type wrong json? Let's try that out!

- Type `{ invalid json }` then press enter

```
{ invalid json }
[2026-05-03T01:33:30,972][WARN ][logstash.codecs.jsonlines][main][ec4dc6e69fe80f76929bc425b22589d91cdaa9a02884a9c82a5d791602b5e334] JSON parse error, original data now in message field {:message=>"Unexpected character ('i' (code 105)): was expecting double-quote to start field name\n at [Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); line: 1, column: 4]", :exception=>LogStash::Json::ParserError, :data=>"{ invalid json }"}
{
  "message" => "{ invalid json }",
  "event" => {
    "original" => "{ invalid json }\n"
  },
  "tags" => [
    [0] "_jsonparsefailure"
  ],
  "@timestamp" => 2026-05-02T22:33:30.976653Z,
  "@version" => "1",
    "host" => {
    "hostname" => "Nvs-MacBook-Pro.local"
  }
}
```

- Logstash keeps a copy of our invalid event, which we can action as we wish later
  - e.g. sending an email, alert, or discarding it later.

> Note:
>
> - This current pipeline can currently handle only one line at a time.
> - If we we're to enter multiline json, we'd get errors. We'll take care of this later.
