# How Filebeat works

Filebeat keeps track of files it has read

- When file beat starts up, it starts one or more input
  - [There are many input types](https://www.elastic.co/docs/reference/beats/filebeat/configuration-filebeat-options#filebeat-input-types)
  - We'll focus on file inputs
  - A file input may match glob patterns
- For every matched file, the input creates a harvester
  - Reads the file and keeps track of how much of the file has been read
  - This information is kept in a registry, which we'll explore
  - The harvester reads the files line by line
- THe read data is then submitted to `libbeat`
  - Is a shared library that all of the beats build on top of
  - Contains code that aggregates data and sends it to the configured output
  - It can group multiple lines, for say, elasticsearch, to help save on bandwidth

![harvesters](media/41-1-harvesters.webp)

Where did we configure inputs though? Check `filebeats.yml`:

```yaml
filebeat.inputs:
  # Each - is an input. Most options can be set at the input level, so
  # you can use different inputs for various configurations.
  # Below are the input-specific configurations.

  # filestream is an input for collecting log messages from files.
  - type: filestream

    # Unique ID among all inputs, an ID is required.
    id: my-filestream-id

    # Change to true to enable this input configuration.
    enabled: false
```

Okay, that was disabled, that's not it. Let's check the apache module (`bin/filebeat-9.3.4/module/apache/access/manifest.yml`)

```
module_version: 1.0

var:
  - name: paths
    default:
      - /var/log/apache2/access.log*
      - /var/log/apache2/other_vhosts_access.log*
      - /var/log/httpd/access_log*
    os.darwin:
      - /usr/local/var/log/apache2/access_log*
    os.windows:
      - "C:/tools/Apache/httpd-2.*/Apache24/logs/access.log*"
      - "C:/Program Files/Apache Software Foundation/Apache2.*/logs/access.log*"

ingest_pipeline: ingest/pipeline.yml
input: config/access.yml

requires.processors:
- name: user_agent
  plugin: ingest-user-agent
- name: geoip
  plugin: ingest-geoip
```

- You'll see that we have an input key `input: config/access.yml`

```yaml
type: log
paths:
{{ range $i, $path := .paths }}
 - {{$path}}
{{ end }}
exclude_files: [".gz$"]
processors:
  - add_fields:
      target: ''
      fields:
        ecs.version: 1.12.0
```

- It contains the configuration the way we'd configure it in `filebeat.yml`
  - Type is set to `log`
  - The paths are looped through, and added to the configuration
  - A harvester is started for each file
  - We then ignore files with `exclude_files` that we don't need to process

## Understanding the Filebeat registry

- Each input keeps the state of each file in memory
- This data is cached to file though in intervals, to ensure that when the filebeat is restarted, it has a close-enough estimate of what **byte offset** to read from

![registry](media/41-2-registry.webp)

## Understanding the at-least-once delivery

- Filebeat tries to send an event atleast once
- It may retry to send the event until the output acknowledges the event

![delivery](media/41-3-delivery.webp)

Why `at-least-once` though and not `exactly-once`?

- If filebeat is forcefully shutdown before the output acknowledges the event, it will send the event to the output again once started.

If you want to prevent this edge_case, theres a config called `shutdown_timeout` option:

- The `shutdown_timeout` option makes Filebeat wait X seconds before shutting down.
- If the X seconds pass and no acknowledgement is given, then that's when we run the risk of the duplicate sending of events
- https://www.elastic.co/docs/reference/beats/filebeat/configuration-general-options#shutdown-timeout

## Key-takeaways

- An input starts up a harvester for each file matched by its file pattern
- Harvesters read files and keep track of their offsets
- The file offsets and other information is persisted to a registry
- Each Filebeat event is delivered at least once
- This is done by keeping track of delivery states for processed events
