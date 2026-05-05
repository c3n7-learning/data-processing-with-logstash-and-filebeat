# Processing more access logs

We want to process a bazillion logs.

- First, let's delete the old logs

```
GET /_cat/indices?

DELETE /filebeat-9.3.4-2017-09-20
```

- If filebeat was running, stop it
- Now download the 30 day access logs:
  - https://github.com/codingexplained/data-processing-with-logstash/blob/master/data/apache-access-logs.zip
- Then extract them to:
  - `bin/logstash-9.3.4/event-data`

- Update `bin/filebeat-9.3.4/modules.d/apache.yml` to match the glob pattern `access_log_**`:

```yaml
# Module: apache
# Docs: https://www.elastic.co/guide/en/beats/filebeat/9.3/filebeat-module-apache.html

- module: apache
  # Access logs
  access:
    enabled: true

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    # glob paths are supported, e.g. access_*.log
    var.paths:
      [
        "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access_*.log",
      ]

  # Error logs
  error:
    enabled: false

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    #var.paths:
```

Start up the services

- Elasticsearch
- Kibana
- Logstash
- Finally `filebeat`

```shell
rm data/registry/filebeat/log.json && ./filebeat -e
```

Processing stuff might take a while:

- After a while, check how things look in Kibana Dev Tools.

```
GET /_cat/indices

GET /filebeat-9.3.4-2017-09-*/_search
```

- You'll see

```
{
  "took": 377,
  "timed_out": false,
  "_shards": {
    "total": 30,
    "successful": 30,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "eq"
    },
    "max_score": 1,
    "hits": []
  }
}
```

- The dashboard won't work, because the instructor's course is OLD.

![instructor's dashboard](media/43-1-apache-dashboard.webp)
