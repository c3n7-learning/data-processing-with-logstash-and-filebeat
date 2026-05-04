# Handling multiline events - the easy way

It's not always easy to determine the pattern:

- Sometimes it might be hard to create a `regex` for error logs
- There's a boolean flag called `negate`
- Allows us to match the first line of an event

The error logs we're dealing with are from `apache tomcat`:

- The error always begins with a timestamp
- There's a grok pattern for that:
  - https://github.com/logstash-plugins/logstash-patterns-core/blob/main/patterns/legacy/java

```conf
codec => multiline {
    pattern => "^%{CATALINA_DATESTAMP}"
    negate => true
    what => "previous"
    auto_flush_interval => 5
}
```

Our `pipeline.conf` now looks like:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_*.log"
        start_position => "beginning"
    }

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
    if [headers][request_path] =~ "error" or [path] =~ "errors" {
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
    }

    mutate {
        remove_field => [ "headers", "@version", "host" ]
    }
}

output {
    if [type] == "access" {
        elasticsearch {
            hosts => [ "http://127.0.0.1:9200" ]
            # index = "%{type}_%{+YYY.MM.dd}"
            document_type => "default"
            http_compression => true

            # Authentication
            user => "elastic"
            password => "S6FdxwKRBSjMsV=+E2rk"
        }
    } else {
        stdout {
            codec => rubydebug
        }
    }
}
```

Now, restart logstash

1. delete the `.sincedb files`

- `rm bin/logstash-9.3.4/data/plugins/inputs/file/.sincedb*`

2. Reset the `java_errors.log` to only have the first error. Ensure the last line is an empty new line
3. Start logstash

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

After 5 seconds, we'll see the event!

- You can process the second event if you wish.
