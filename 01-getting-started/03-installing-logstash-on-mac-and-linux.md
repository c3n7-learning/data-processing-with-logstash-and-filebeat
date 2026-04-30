# Installing Logstash on Mac/Linux

- Is mostly written in Ruby, but uses JRuby for its runtime

## Hands-On

- Download Logstash: https://www.elastic.co/downloads/logstash

- macOS Gatekeeper warnings: https://www.elastic.co/docs/reference/logstash/running-logstash-command-line

```shell
xattr -d -r com.apple.quarantine logstash-9.3.4-darwin-aarch64.tar.gz
```

- Then extract it:

```shell
tar -xzvf logstash-9.3.4-darwin-aarch64.tar.gz
```

## Directory Structure

The directory will look as follows:

- `bin` - we're interested in the file called "logstash"
- `config` - configs go here
- `data` - contains various kinds of data that logstash uses internally
- `jdk.app`
- `lib`
- `logs`contains logs. Will be populated once we start up logstash
- `logstash-core`
- `logstash-core-plugin-api`
- `vendor`
- `x-pack`

## Let's run it

Run this command. We'll explain it later

```shell
bin/logstash -e "input { stdin { } } output { stdout { } }"
```

Once all is well, you should see:

```
[2026-05-01T00:01:40,319][INFO ][logstash.javapipeline    ][main] Pipeline Java execution initialization time {"seconds"=>0.18}
[2026-05-01T00:01:40,333][INFO ][logstash.javapipeline    ][main] Pipeline started {"pipeline.id"=>"main"}
The stdin plugin is now waiting for input:
[2026-05-01T00:01:40,339][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
```

## Stopping it

Just press `CTRL`+`C`
