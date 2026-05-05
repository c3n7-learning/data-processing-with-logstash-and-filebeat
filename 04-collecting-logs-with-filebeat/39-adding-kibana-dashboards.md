# Adding Kibana Dashboards

- Let's add the dashboards that ship with filebeat

Pre-requisites

- You need to have `elasticsearch` and `kibana`

## Set-Up

Open `filebeat.yml` and scroll down to `setup.kibana`:

- Enable the `host` line

```yaml
setup.kibana:
  # Kibana Host
  # Scheme and port can be left out and will be set to the default (http and 5601)
  # In case you specify and additional path, the scheme is required: http://localhost:5601/path
  # IPv6 addresses should always be defined as: https://[2001:db8::1]:5601
  host: "localhost:5601"

  # Kibana Space ID
  # ID of the Kibana Space into which the dashboards should be loaded. By default,
  # the Default Space will be used.
  #space.id:
```

Now we're ready to add the dashboards. There are two ways

1. Using the setup command

```shell
./filebeat -e setup --dashboards
```

or When `logstash` is enabled (e.g. our case)

- This might take a while

```shell
./filebeat setup \
  -E output.logstash.enabled=false \
  -E 'output.elasticsearch.hosts=["localhost:9200"]' \
  -E 'output.elasticsearch.username="elastic"' \
  -E 'output.elasticsearch.password="S6FdxwKRBSjMsV=+E2rk"' \
  -E 'setup.ilm.overwrite=true' \
  -E setup.kibana.host=localhost:5601
```

- Output:

```
Index setup finished.
Loading dashboards (Kibana must be running and reachable)
Loaded dashboards
Loaded Ingest pipelines
```

2. Another option is to enable dashboards in `filebeat.yml` (**recommended**)
   - Dashboards will be added to kibana every time `filebeat` starts
   - The requirement though is that kibana must be up and running everytime filebeat is started

```
setup.dashboards.enabled: true
```

## Summary

- Dashboards can be added with a command, or automatically when Filebeat starts up
- Prefer adding dashboards at startup if Filebeat can access Kibana
- Otherwise, use the the command, and be sure to run it after upgrading Filebeat
