# Processing Our First Event

We need to configure our first pipeline

- We'll use inputs/outputs for now
- How do we do this? By writing a configuration file
- Logstash uses a propietary format

## Simple event input/output

We can define a pipeline configuration as an argument when starting Logstash

- We'll define a pipeline that:
  - Listening to events via stdin
  - Outputs events on stdout
- We'll just enter some text in the terminal and see the text that is output

```shell
bin/logstash -e "input { stdin { } } output { stdout { } }"
```

- `-e`: allows us to pass a pipeline configration directly as an argument
- `input` section:
  - `{ }` an object, in logstash this is called a hash
  - here we define how we want to listen to events
  - we specify the `stdin { }` input plugin
- `output` section:
  - `{ }` an object, in logstash this is called a hash
  - here we define where we want to output the events
  - we specify the `stdout { }` output plugin

> Note:  
> Add the `--debug` flag to see more detailed output.

In the same terminal, type "Hello World" then press enter

```
[2026-05-03T01:08:32,091][INFO][logstash.agent] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
Hello World
{
      "@version" => "1",
    "@timestamp" => 2026-05-02T22:09:11.011833Z,
       "message" => "Hello World",
         "event" => {
        "original" => "Hello World"
    },
          "host" => {
        "hostname" => "Nvs-MacBook-Pro.local"
    }
}
```

## File-based configuration

We've configured a simple argument-based pipeline configuration.
In `config/pipelines/pipeline.conf` add:

- We can use any extension, as long as the text is in this format. Same applies for the filename. But it's good convention to name your files as above

```conf
input {
    stdin {

    }
}

output {
    stdout {

    }
}
```

Stop logstash (`CTRL` + `C`) then start it again:

```shell
bin/logstash -f config/pipelines/pipeline.conf
```

Test that things work, type `Hello World` then enter. You'll see the processed event:

```
[2026-05-03T01:13:28,177][INFO ][logstash.agent] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
Hello World
{
         "event" => {
        "original" => "Hello World"
    },
      "@version" => "1",
    "@timestamp" => 2026-05-02T22:13:58.120940Z,
       "message" => "Hello World",
          "host" => {
        "hostname" => "Nvs-MacBook-Pro.local"
    }
}
```

- Why `processed` event? Well, even though we haven't defined how to process the document, logstash creates a couple of fields for us.
- We can actually see this by using a codec called `Ruby Debug`.
  - A codec is a way to encode/debug data.
  - the `rubydebug` codec uses a library called `awesome_prints`

In `config/pipelines/pipeline.conf` update it to:

```conf
input {
    stdin {

    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

Restart logstash then enter "Hello World":

- We see the output as JSON.
- Please note that the instructor only saw JSON after adding this `rubydebug` codec. For us, seems this codec is a default

```
[2026-05-03T01:17:43,872][INFO ][logstash.agent] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
Hello World
{
       "message" => "Hello World",
      "@version" => "1",
    "@timestamp" => 2026-05-02T22:17:47.316630Z,
          "host" => {
        "hostname" => "Nvs-MacBook-Pro.local"
    },
         "event" => {
        "original" => "Hello World"
    }
}
```

The fields are:

- `@timestamp`: contains the timestamp for when the event was processed by logstash
- `@version`: is used by logstash internally, we'll probably never have to interact with this field
- `hostname`: will probably be an IP Address when not running logstash locally
- `message`: the raw event
