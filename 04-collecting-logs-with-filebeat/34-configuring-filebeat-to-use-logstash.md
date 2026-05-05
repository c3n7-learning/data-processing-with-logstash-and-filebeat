# Configuring Filebeat to use LogStash

Take a look at:

- `bin/filebeat-9.3.4/filebeat.reference.yml`
- This file documents all configurable options

Configuring the config file (`/bin/filebeat-9.3.4/filebeat.yml`:)

- Scroll down to `outputs` and comment out `elasticsearch` configs, then enable `logstash` configs:

```yaml
# output.elasticsearch:
#   # Array of hosts to connect to.
#   hosts: ["localhost:9200"]

#   # Performance preset - one of "balanced", "throughput", "scale",
#   # "latency", or "custom".
#   preset: balanced

# ...

output.logstash:
  # The Logstash hosts
  hosts: ["localhost:5044"]
```

Success! Filebeat will now send events to logstash

- We'll deal with input in the next lecture
