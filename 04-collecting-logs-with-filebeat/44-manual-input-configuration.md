# Manual Iput Configuration

- We've currently relied on the defaults for filebeat
- The only thing we've changed is the path that the apache module should read from

What if you want to collect logs for a system without a default filebeat-module?

- Or, what if we want to have a global config?
- We'll see how to achieve everything we have, without the apache module.

## Hands-On

Pre-Requisites

- Ensure filebeat is not running

### Clean-up

Delete the current indices

- In Kibana's dev tools:

```
# Allow deletion of glob patterns
PUT /_cluster/settings
{
    "transient": {
        "action.destructive_requires_name": false
    }
}

DELETE /filebeat-*
```

Delete the registry file, so we can re-process the files again

```shell
rm bin/filebeat-9.3.4/data/registry/filebeat/log.json
```

Delete the apache module

```shell
$ ./filebeat modules disable apache

Disabled apache
```

### Global Config

Open `bin/filebeat-9.3.4/filebeat.yml`, so we can enter our custom input:

- Scroll down to the `filebeat.inputs` section, then enable it:

```yaml
enabled: true
```

- Then configure `filebeat` to read our access files.
  - We only need to work with the small file, thus we've removed the glob

```yaml
paths:
  - "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
```

- Let's ignore `.gz` files. Scroll down in the same group to see:

```yaml
# Exclude files. A list of regular expressions to match. Filebeat drops the files that
# are matching any regular expression from the list. By default, no files are dropped.
prospector.scanner.exclude_files: [".gz$"]
```

- Our `filebeat.yml` file looks like:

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
    enabled: true

    # Paths that should be crawled and fetched. Glob based paths.
    paths:
      - "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
      #- c:\programdata\elasticsearch\logs\*

    # Exclude lines. A list of regular expressions to match. It drops the lines that are
    # matching any regular expression from the list.
    # Line filtering happens after the parsers pipeline. If you would like to filter lines
    # before parsers, use include_message parser.
    #exclude_lines: ['^DBG']

    # Include lines. A list of regular expressions to match. It exports the lines that are
    # matching any regular expression from the list.
    # Line filtering happens after the parsers pipeline. If you would like to filter lines
    # before parsers, use include_message parser.
    #include_lines: ['^ERR', '^WARN']

    # Exclude files. A list of regular expressions to match. Filebeat drops the files that
    # are matching any regular expression from the list. By default, no files are dropped.
    prospector.scanner.exclude_files: [".gz$"]
```

Logstash's `apache.conf` currently drops new files because of this section.

- We could comment it out like this, but we won't do that

```conf
# if [event][module] != "apache" {
# 	drop { }
# }
```

- Alternatively, we could add the field to `filebeat.yml`

```yaml
# Optional additional fields. These fields can be freely picked
# to add additional information to the crawled log files for filtering
fields:
  event:
    module: "apache"
    dataset: "apache.access"
```

Lastly, by default, filebeat adds our custom fields within a custom dictionary called fields.

- This looks like `[fields][event][dataset]` instead of `[event][dataset]`
- We can change this though using `fields_under_root`
- Technically, this is a "hack". For a real use-case, ideally we shouldn't use this

```yaml
# Optional additional fields. These fields can be freely picked
# to add additional information to the crawled log files for filtering
fields:
  event:
    module: "apache"
    dataset: "apache.access"

fields_under_root: true
```

The section now looks like:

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
    enabled: true

    # Paths that should be crawled and fetched. Glob based paths.
    paths:
      - "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
      #- c:\programdata\elasticsearch\logs\*

    # Exclude lines. A list of regular expressions to match. It drops the lines that are
    # matching any regular expression from the list.
    # Line filtering happens after the parsers pipeline. If you would like to filter lines
    # before parsers, use include_message parser.
    #exclude_lines: ['^DBG']

    # Include lines. A list of regular expressions to match. It exports the lines that are
    # matching any regular expression from the list.
    # Line filtering happens after the parsers pipeline. If you would like to filter lines
    # before parsers, use include_message parser.
    #include_lines: ['^ERR', '^WARN']

    # Exclude files. A list of regular expressions to match. Filebeat drops the files that
    # are matching any regular expression from the list. By default, no files are dropped.
    prospector.scanner.exclude_files: [".gz$"]

    # Optional additional fields. These fields can be freely picked
    # to add additional information to the crawled log files for filtering
    fields:
      event:
        module: "apache"
        dataset: "apache.access"

    fields_under_root: true
```

In kibana Dev Tools, run this to ensure the data was sent:

```
GET /_cat/indices

GET /filebeat-9.3.4-2017-09-20/_search
```

Output:

```json
{
  "took": 12,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 34,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": []
  }
}
```
