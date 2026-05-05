# Enabling the Apache Module

This is done by the CLI.

- It can be done manually as well, but hte CLI would be faster

```shell
$ cd bin/filebeat-9.3.4/
$ ./filebeat modules enable apache

Enabled apache
```

- This configures filebeat to work with apache files.
- This works well in a production environment
- For our local environment, we might need to change this

If we open the `bin/filebeat-9.3.4/module` directory, we'll see the modules that `filebeat` ships with.

- In here you should see `apache`

```shell
$ cd bin/filebeat-9.3.4/module/apache
$ ls
access     error      module.yml

$ cd access
$ ls
config       ingest       manifest.yml
```

Open `bin/filebeat-9.3.4/module/apache/access/manifest.yml`:

- You'll see something like this

```yaml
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

Let's override the paths in `bin/filebeat-9.3.4/modules.d/apache.yml`

- we should **never** update files in `modules` directory, only the ones in `modules.d` are overridable
- the `modules.d` directory currently has only `apache.yml`.
- the rest have the `.disabled` extension
- part of what the command that we run earlier does, is to enable this file

Update `bin/filebeat-9.3.4/modules.d/apache.yml`:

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
        "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log",
      ]

  # Error logs
  error:
    enabled: false

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    #var.paths:
```
