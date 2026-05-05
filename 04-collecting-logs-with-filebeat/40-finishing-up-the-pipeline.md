# Finishing Up the Pipeline

Pre-requisites

1. `ecs_compatibility` mode:
   - in `bin/logstash-9.3.4/config/logstash.yml`:

```yaml
pipeline.ecs_compatibility: v8
```

2. All services are stopped

## Set-Up

Edit `bin/logstash-9.3.4/config/pipelines/access.conf`:

- This is optional, as implicitly all events will have this, but, _explicit is better than implicit_

```conf
filter {
    if [event][dataset] != "apache.access" {
        drop { }
    }
}
```

Next we need to parse the message as we did before in earlier sections

- Wait, what? So what does file beat do other than read the raw files and send them?
- Shouldn't it format it and parse the fields and such!
- Open `bin/filebeat-9.3.4/module/apache/access/manifest.yml`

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

- You can see this `ingest_pipeline: ingest/pipeline.yml`. Open it
  - You'll see that the ingest pipeline is a simpler version of what logstash can do
  - It doesn't provide close to the capabilities that Logstash provides
- The default behavior is to send data to Elasticsearch
  - Filebeat parses the data before it sends it to elasticsearch via this simple pipeline
- We want to do things using logstash though
- We will create our `access.conf` by "stealing" from this `ingest/pipeline.yml`

In `access.conf`:

```conf
input {
  beats {
  	port => 5044
  	host => "0.0.0.0"
  }
}

filter {
	if [event][module] != "apache" {
		drop { }
	}

	if [event][dataset] == "apache.access" {
		grok {
			match => {
				"message" => [
					"%{IPORHOST:[source][address]} - %{DATA:[user][name]} \[%{HTTPDATE:[apache][access][time]}\] \"%{WORD:[http][request][method]} %{DATA:[url][original]} HTTP/%{NUMBER:[http][version]}\" %{NUMBER:[http][response][status_code]:long} (?:%{NUMBER:[http][response][body][bytes]:long}|-)( \"%{DATA:[http][request][referrer]}\")?( \"%{DATA:[user_agent][original]}\")?",

			        "%{IPORHOST:[source][address]} - %{DATA:[user][name]} \[%{HTTPDATE:[apache][access][time]}\] \"-\" %{NUMBER:[http][response][status_code]:long} -",

			        "\[%{HTTPDATE:[apache][access][time]}\] %{IPORHOST:[source][address]} %{DATA:[apache][access][ssl][protocol]} %{DATA:[apache][access][ssl][cipher]} \"%{WORD:[http][request][method]} %{DATA:[url][original]} HTTP/%{NUMBER:[http][version]}\" %{NUMBER:[http][response][body][bytes]:long}"
				]
			}

			remove_field => "message"
		}

		if "_grokparsefailure" in [tags] {
			drop { }
		}

		grok {
			match => {
				"[source][address]" => "^(%{IP:[source][ip]}|%{HOSTNAME:[source][domain]})$"
			}
		}

		mutate {
			add_field => { "[event][created]" => "%{@timestamp}" }
		}

		date {
			match => [ "[apache][access][time]", "dd/MMM/yyyy:H:m:s Z" ]
			remove_field => "[apache][access][time]"
			locale => "en-US"
		}

		useragent {
			source => "[user_agent][original]"
			target => "ua_tmp"

			add_field => {
				"[user_agent][device][name]" => "%{[ua_tmp][device]}"
				"[user_agent][os][name]" => "%{[ua_tmp][os_name]}"
			}
		}

		# OS version ECS compatibility
		if [ua_tmp][os_major] {
			mutate {
				add_field => {
					"[user_agent][os][version]" => "%{[ua_tmp][os_major]}"
				}
			}

			if [ua_tmp][os_minor] {
				mutate {
					replace => {
						"[user_agent][os][version]" => "%{[user_agent][os][version]}.%{[ua_tmp][os_minor]}"
					}
				}

				if [ua_tmp][os_patch] {
					mutate {
						replace => {
							"[user_agent][os][version]" => "%{[user_agent][os][version]}.%{[ua_tmp][os_patch]}"
						}
					}

					if [ua_tmp][os_build] {
						mutate {
							replace => {
								"[user_agent][os][version]" => "%{[user_agent][os][version]}.%{[ua_tmp][os_build]}"
							}
						}
					}
				}
			}

			mutate {
				add_field => {
					"[user_agent][os][full]" => "%{[user_agent][os][name]} %{[user_agent][os][version]}"
				}
			}
		}

		# User agent version ECS compatibility
		if [ua_tmp][major] {
			mutate {
				add_field => {
					"[user_agent][version]" => "%{[ua_tmp][major]}"
				}
			}

			if [ua_tmp][minor] {
				mutate {
					replace => {
						"[user_agent][version]" => "%{[user_agent][version]}.%{[ua_tmp][minor]}"
					}
				}

				if [ua_tmp][patch] {
					mutate {
						replace => {
							"[user_agent][version]" => "%{[user_agent][version]}.%{[ua_tmp][patch]}"
						}
					}

					if [ua_tmp][build] {
						mutate {
							replace => {
								"[user_agent][version]" => "%{[user_agent][version]}.%{[ua_tmp][build]}"
							}
						}
					}
				}
			}
		}

		mutate {
			remove_field => ["ua_tmp"]
		}

		geoip {
			source => "[source][ip]"
			target => "[source][geo]"
		}
	} else if [event][dataset] == "apache.error" {
		grok {
			match => {
				"message" => [
					"\[%{APACHE_TIME:[apache][error][timestamp]}\] \[%{LOGLEVEL:[log][level]}\]( \[client %{IPORHOST:[source][address]}\])? %{GREEDYDATA:[message]}",

          			"\[%{APACHE_TIME:[apache][error][timestamp]}\] \[%{DATA:[apache][error][module]}:%{LOGLEVEL:[log][level]}\] \[pid %{NUMBER:[process][pid]:long}(:tid %{NUMBER:[process][thread][id]:long})?\]( \[client %{IPORHOST:[source][address]}\])? %{GREEDYDATA:[message]}"
				]
			}
			pattern_definitions => {
				"APACHE_TIME" => "%{DAY} %{MONTH} %{MONTHDAY} %{TIME} %{YEAR}"
			}
		}

		date {
			match => [ "[apache][error][timestamp]", "EEE MMM dd H:m:s yyyy", "EEE MMM dd H:m:s.SSSSSS yyyy" ]
			remove_field => "[apache][error][timestamp]"
			locale => "en-US"
		}

		grok {
			match => {
				"[source][address]" => "^(%{IP:[source][ip]}|%{HOSTNAME:[source][domain]})$"
			}
		}

		geoip {
			source => "[source][ip]"
			target => "[source][geo]"
		}
	}
}

output {
    elasticsearch {
        # The port 9200 is inferred implicitly if not specified
        hosts => "localhost"

        # By default, logstash adds an index template, disable that
        # otherwise we'd have a template in the format logstash-*
        # We already have an index pattern so no need
        manage_template => false

        # this will result in filebeat-9.3.4-2026-05-14
        index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY-MM-dd}"

        # Authentication
        user => "elastic"
        password => "S6FdxwKRBSjMsV=+E2rk"
	}

	stdout {
		codec => rubydebug {
			metadata => true
		}
	}
}
```

## Test it out

- Start Elasticsearch + Kibana
- Ensure the pipeline is running. If not, run:

```shell
bin/logstash --config.reload.automatic
```

- Now start filebeat

```shell
./filebeat -e
```

- You won't see the Harvester run
- This is because filebeat keeps track of files it has read. Kinda like `.sincedb_*` but not really

## Lecture Summary

- Porting the Elasticsearch ingest pipeline to Logstash ensures that Elasticsearch receives the data it expects
- Feel free to do additional filtering within the pipeline
- The "useragent" filter plugin adds fields in a format that is not ECS compatible; therefore we must manually restructure the data for now
- Make sure that the Elasticsearch index matches the index pattern defined within the index template
