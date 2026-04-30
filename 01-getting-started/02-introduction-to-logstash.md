# Introduction to Logstash

## What is Logstash

- Is an open source event processing engine
- Supports many data sources and destinations
- Logstash can manipulate data, too
  - Cleaning or enriching data
- Is flexible, can be configured through _Pipeline Configurations_

## What is a pipeline

- Is an orchestration of plugins
- Plugins receive, manipulate, or ship data
  - You can install or build plugins

```
pipeline = input + (filter) + output
```

- Each phrase use plugins
- Input/output phrases can include codes
  - codecs change data representation

## Stashes

- Processed events are sent to stashes
- A stash is a destination, e.g. Elasticsearch or Kafka

## More...

- **Logstash is not limited to processing logs!**
- Handles XML, CSV, JSON, etc. alike
- Data can come over files or HTTP

Data storage

- There's **strong synergy with Elasticsearc & Kibana + Beats**
- ELK stack & Elastic Stack

## Why Logstash?

- Because it's awesome!
- Decoupled architecture
  - Centralized event processing done at Logstash
