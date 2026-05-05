# Preparing a simple Logstash pipeline

- Let's now turn our attention to logstash
- We need a pipeline that listens to filebeat

Open `bin/logstash-9.3.4/config/pipelines.yml`

- We have reset everything we added in previous lectures
- We'll be configuring it from scratch
- Add the following:

```yaml
- pipeline.id: access_logs
  path.config: "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/access.conf"
```

Create/update `bin/logstash-9.3.4/config/pipelines/access.conf` to look like:

- by convention, we should listen to `5044`, though we can use any port of our choice.

```conf
input {
    beats {
        port => 5044
        host => "0.0.0.0"
    }
}

output {
    stdout {
        codec => rubydebug {
            metadata => true
        }
    }
}
```

- This is all we need!

Let's start the pipeline

- Start logstash

```shell
bin/logstash --config.reload.automatic
```

We'll see:

```
[...][INFO ][logstash.inputs.beats    ][access_logs] Starting input listener {:address=>"0.0.0.0:5044"}
[...][INFO ][logstash.javapipeline    ][access_logs] Pipeline started {"pipeline.id"=>"access_logs"}
[...][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:access_logs], :non_running_pipelines=>[]}
[...][INFO ][org.logstash.beats.Server][access_logs][45d42efdd80cf866883433b7dda32e9019864dfff8c4401026c21ee3892ddafe] Starting server on port: 5044
```

Now we're ready to start `Filebeat`
