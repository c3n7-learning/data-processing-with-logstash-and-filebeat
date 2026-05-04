# Running Multiple Pipelines

## Issues with current pipeline

- Handles different kinds of events
  - Leads to higher complexity (tagging events, conditional statements, etc.)
- The frequency of each event type differs
  - There are more access logs that error logs, so we should adjust the batch size, etc
  - If Output A goes down, events won't go to Output B as well
- Causes unnecessary "downtime"
  - Adjusting handling of error logs, will pause all event types while restarting

## How to fix it?

We could run multiple instances

- This introduces the complexity of running multiple instances though
- Resource usage also is higher, because each instance takes up its own JVM set of resources  
  ![multiple pipelines](media/30-1-multiple-instance.webp)

We could run multiple pipelines in one instance

- ![multiple pipelines](media/30-2-multiple-pipelines.webp)

## Multiple pipelines within one Logstash instance

Pipeliens are configured within a file named `pipelines.yml`

- `/path/to/logstash/config/pipelines.yml` (can be configured with `path.settings`)

```yaml
- pipeline.id: user_searched
  pipeline.batch.size: 50
  path.config: "/path/to/logstash/config/pipelines/searched.conf"
- pipeline.id: user_clicked_search_result
  pipeline.batch.size: 10
  config.string: "input { http { } } output { stdout { } }"
```

Explanation:

- we have two pipelines
- we can define the config for the pipeline inline (`config.string`) or in another file (`path.config`)
  Note that:
- We can add various configuration options the way they have been added in the main configuration files
- Any config set here (`pipelines.yml`) overrides anything set in `logstash.yml`

Edit `pipelines.yml`

- Append these lines

```yaml
- pipeline.id: access_logs
  # pipeline.batch.size: 125
  path.config: "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/access.conf"
- pipeline.id: error_logs
  # pipeline.batch.size: 1
  path.config: "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/errors.conf"
```

Create `access.conf`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
        start_position => "beginning"
    }
}

filter {
    mutate {
        replace => { type => "access" }
    }

    grok {
        match => {
            "message" => '%{HTTPD_COMMONLOG} "%{GREEDYDATA:referrer}" "%{GREEDYDATA:agent}"'
        }
    }

    if "_grokparsefailure" in [tags] {
        # drop the event
        drop { }
    }

    useragent {
        source => "agent"
        target => "ua"
    }

    # Admin pages
    if [request] =~ /^\/admin\// {
        drop { }
    }

    # Static fields
    if [request] =~ /^\/js\//
        or [request] =~ /^\/css\//
        or [request] in [ "/robots.txt", "/favicon.ico" ] {
        drop { }
    }

    # Crawlers
    if [ua][device] == "Spider" {
        drop { }
    }

    mutate {
        convert => {
            "response" => "integer"
            "bytes" => "integer"
        }
    }

    date {
        match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
        remove_field => [ "timestamp" ]
        locale => "en-US"
    }

    geoip {
        source => "clientip"
    }

    mutate {
        remove_field => [ "headers", "@version", "host" ]
    }
}

output {
    # elasticsearch {
    #     hosts => [ "http://127.0.0.1:9200" ]
    #     # index = "%{type}_%{+YYY.MM.dd}"
    #     document_type => "default"
    #     http_compression => true

    #     # Authentication
    #     user => "elastic"
    #     password => "S6FdxwKRBSjMsV=+E2rk"
    # }

    stdout {
        codec => rubydebug {
            metadata => true
        }
    }
}
```

Create `errors.conf`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/java_errors.log"
        start_position => "beginning"

        codec => multiline {
            pattern => "^%{CATALINA_DATESTAMP}"
            negate => true
            what => "previous"
            auto_flush_interval => 5
        }
    }
}

filter {
    mutate {
        replace => { type => "error" }
    }

    grok {
        match => { "message" => "%{CATALINA_DATESTAMP:[@metadata][timestamp]} %{LOGLEVEL:level} %{JAVACLASS:class}: (?<msg>.+?(?=(\r\n|\r|\n)))" }
    }

    date {
        match => [ "[@metadata][timestamp]", "MMM dd, yyyy HH:mm:ss a" ]
        locale => "en-US"
    }

    mutate {
        remove_field => [ "headers", "@version", "host" ]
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

Now start logstash:

1. delete the `.sincedb files`
   - `rm bin/logstash-9.3.4/data/plugins/inputs/file/.sincedb*`
2. delete the access logs containing thousands of events:
   - `rm bin/logstash-9.3.4/event-data/apache_access_2017-*.log`
3. Reset the `java_errors.log` to only have the first error. Ensure the last line is an empty new line
4. Start logstash
   - `logstash` will read the path for the configuration files now from `pipelines.yml`

```shell
bin/logstash --config.reload.automatic
```

You'll see this plus the events:

```
[2026-05-04T06:33:26,081][INFO ][logstash.agent] Pipelines running {:count=>2, :running_pipelines=>[:error_logs, :access_logs], :non_running_pipelines=>[]}
```
