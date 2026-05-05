# Clearing the registry

Ensure filebeat is not running.

- This is just a file containing `json`.
- Open `bin/filebeat-9.3.4/data/registry/filebeat`
  - You'll see `log.json` and `meta.json`
  - You'll see that `log.json` contains the byteoffsets in `ndjson` format

`log.json` has things like:

```json
{
  "k": "filebeat::logs::native::107169542-16777232",
  "v": {
    "timestamp": [773477732280, 1777908749],
    "ttl": -1,
    "type": "log",
    "identifier_name": "native",
    "source": "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log",
    "offset": 8164,
    "FileStateOS": {
      "inode": 107169542,
      "device": 16777232,
      "uid": 114212857,
      "gid": 249513901
    },
    "id": "native::107169542-16777232",
    "prev_id": ""
  }
}
```

- You can see the offset

So to clear:

- We could edit `log.json` and edit the offset
- Or we could just delete `log.json`. We'll do that. Delete it.

Now start filebeat:

- Ensure logstash, ES and kibana are running as well.

```shell
./filebeat -e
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

## Dashboards

- In Analytics -> Dashboards, you'll see a number of dashboards
- You'll see a number of dashboards for all filebeat modules
- Search for apache and open the dashboard

![apache dashboard](media/42-1-apache-dashboard.webp)

## Key takeaways

- The registry file is located at data/registry/filebeat/data.json
- Delete the file to clear the registry
- Remember to set the month to September 2017 when viewing the Kibana dashboard
