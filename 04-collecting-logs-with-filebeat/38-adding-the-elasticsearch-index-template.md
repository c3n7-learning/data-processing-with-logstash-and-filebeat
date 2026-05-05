# Adding the Elasticsearch index template

- If you want to make use of default configurations, you have to do these steps
- You get the nice stuff like kibana dashboards and such

## Set-Up

Reference of the steps we'll run:

- https://www.elastic.co/docs/reference/beats/filebeat/filebeat-template#load-template-manually
- If you want to do it manually, scroll to the bottom and you'll see instructions for that as well

- We invoke the setup send data to elastic search
- We disabled elasticsearch though
- `-E output.logstash.enabled=false`: disables logstash for this command
- `-E 'output.elasticsearch.hosts=["localhost:9200"]'` enables elasticsearch for this command

```shell
./filebeat -e setup --index-management \
  -E output.logstash.enabled=false \
  -E 'output.elasticsearch.hosts=["localhost:9200"]' \
  -E 'output.elasticsearch.username="elastic"' \
  -E 'output.elasticsearch.password="S6FdxwKRBSjMsV=+E2rk"' \
  -E 'setup.ilm.overwrite=true'
```

We'll see:

```
Index setup finished.
```

In Kibana -> Management -> Dev Tools:

- Run this

```
GET /_index_template/filebeat-*
```

- Output:

```json
{
  "index_templates": [
    {
      "name": "filebeat-9.3.4",
      "index_template": {
        "index_patterns": ["filebeat-9.3.4"],
        "template": {
          "settings": {
            "index": {
              "lifecycle": {
                "name": "filebeat"
              },
              "mapping": {
                "total_fields": {
                  "limit": "12500"
                }
              },
              "refresh_interval": "5s",
              "number_of_shards": "1",
              "max_docvalue_fields_search": "200",
              "query": {
                "default_field": ["..."]
              }
            }
          },
          "mappings": { "...": "..." }
        },
        "composed_of": [],
        "priority": 150,
        "data_stream": {
          "hidden": false,
          "allow_custom_routing": false
        },
        "created_date_millis": 1777890642120,
        "modified_date_millis": 1777890642120
      }
    }
  ]
}
```

Should you want to change the index name:

- https://www.elastic.co/docs/reference/beats/filebeat/change-index-name

Why is the filebeat version added to the index template name as well as the pattern?

- It's named `filebeat-9.3.4`
- When upgrading filebeat, a new index template is created, say `filebeat-9.3.4`
- Kibana dashboards are updated as well
- Thus upgrades only change how data is stored at that point in time
- By default, if elasticsearch output is enabled in filebeat, the upgrade is done automatically
- For our case though, since ES output is disabled, When upgrading filebeat, you need to run the command we ran earlier to create a new index template

## Mappings

Under mappings of the index template (seen in kibana dev tools), we see

- Field names are standardized to work with the ECS standard
- Elastic Common Schema
  - Specifies common field names. Useful when ingesting data from multiple data sources

```json
{
  "apache": {
    "properties": {
      "access": {
        "properties": {
          "ssl": {
            "properties": {
              "cipher": {
                "ignore_above": 1024,
                "type": "keyword"
              },
              "protocol": {
                "ignore_above": 1024,
                "type": "keyword"
              }
            }
          }
        }
      },
      "error": {
        "properties": {
          "module": {
            "ignore_above": 1024,
            "type": "keyword"
          }
        }
      }
    }
  }
}
```

- You'll also see the fields below:

```json
{
  "default_field": [
    "message",
    "tags",
    "agent.ephemeral_id",
    "agent.id",
    "agent.name",
    "agent.type",
    "agent.version",
    "as.organization.name"
    "..."
  ]
}
```

Where do these fields come from? `fields.yml`:

- `bin/filebeat-9.3.4/fields.yml`
- All the fields are defined here
- The index template is also defined using this as a guideline

> Note:
>
> - We only need to go through this if you intend to use the modules shipped with filebeat, or,
> - Or you want to take advantage of the dashboards that come with the module
> - If you don't want to send data to elasticsearch, or you want to own the whole process, no need to do this

## Summary

- Index templates specify settings and mappings for indices matching patterns
- The filebeat version is included in the index template name and patterns to make ugprading Filebeat easy
- When disabling the Elasticsearch output, you must run the command to add the index template after upgrading Filebeat!
- Elastic Common Schema (ECS) is a specification of common fields
- The `fields.yml` file contains the fields for Filebeat modules.
- Used for both the index template and the Filebeat documentation.
