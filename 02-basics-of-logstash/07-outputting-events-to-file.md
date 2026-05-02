# Outputting Events to File

Update `config/pipelines/pipeline.conf`:

- We can have multiple outputs.
- We'll use the `file` plugin
- the `output.txt` path is relative to the logstash directory. We could use an absolute path if we wanted.

Start up logstash:

```shell
bin/logstash -f config/pipelines/pipeline.conf
```

- Type the following: `{ "amount": 10, "quantity": 2 }`

```
[2026-05-03T01:41:58,761][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
{ "amount": 10, "quantity": 2 }
{
      "quantity" => 2,
          "host" => {
        "hostname" => "Nvs-MacBook-Pro.local"
    },
         "event" => {
        "original" => "{ \"amount\": 10, \"quantity\": 2 }\n"
    },
        "amount" => 10,
      "@version" => "1",
    "@timestamp" => 2026-05-02T22:42:05.223715Z
}
[2026-05-03T01:42:05,352][INFO ][logstash.outputs.file    ][main][4c1a800f0aa14965559644c48593a69ce254182446eeea13aa2d0b8d3e3848d4] Opening file {:path=>"/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/output.txt"}
[2026-05-03T01:42:23,765][INFO ][logstash.outputs.file    ][main][4c1a800f0aa14965559644c48593a69ce254182446eeea13aa2d0b8d3e3848d4] Closing file /Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/output.txt
```

- Open `output.txt` and you'll see it like:

```
{"quantity":2,"host":{"hostname":"Nvs-MacBook-Pro.local"},"event":{"original":"{ \"amount\": 10, \"quantity\": 2 }\n"},"amount":10,"@version":"1","@timestamp":"2026-05-02T22:42:05.223715Z"}
```

- You can watch for changes like this in another terminal:

```shell
tail -f bin/logstash-9.3.4/output.txt
```

- Type the following: `{ "amount": 10, "quantity": 1 }` then press enter
- In `output.txt`, you'll see the new line:

```
{"quantity":2,"host":{"hostname":"Nvs-MacBook-Pro.local"},"event":{"original":"{ \"amount\": 10, \"quantity\": 2 }\n"},"amount":10,"@version":"1","@timestamp":"2026-05-02T22:42:05.223715Z"}
{"quantity":1,"host":{"hostname":"Nvs-MacBook-Pro.local"},"event":{"original":"{ \"amount\": 10, \"quantity\": 1 }\n"},"amount":10,"@version":"1","@timestamp":"2026-05-02T22:44:17.024647Z"}
```

- We could format the output formats. We'll explore this later.
