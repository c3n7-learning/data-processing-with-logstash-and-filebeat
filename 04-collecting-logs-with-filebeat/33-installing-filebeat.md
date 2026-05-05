# Installing Filebeat

Download it:

- https://www.elastic.co/downloads/beats/filebeat

macOS Gatekeeper warnings: https://www.elastic.co/docs/reference/logstash/running-logstash-command-line

```shell
xattr -d -r com.apple.quarantine filebeat-9.3.4-darwin-aarch64.tar.gz
```

- Then extract it:

```shell
tar -xzvf filebeat-9.3.4-darwin-aarch64.tar.gz
```
