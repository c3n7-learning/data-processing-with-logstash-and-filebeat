# Processing Apache Error Logs

Download the file from here

- https://github.com/codingexplained/data-processing-with-logstash/blob/master/data/apache-errors.log
- Copy it to `bin/logstash-9.3.4/event-data`

For this course, we'll choose option #2 (single logstash pipeline)

## Clean-Up

- Disable custom file input in `bin/filebeat-9.3.4/filebeat.yml`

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
    enabled: false
```

- Enable the apache module again

```shell
$ ./filebeat modules enable apache

Enabled apache
```

Enable the error path for the apache module:

- `bin/filebeat-9.3.4/modules.d/apache.yml`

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
    enabled: true

    # Set custom paths for the log files. If left empty,
    # Filebeat will choose the paths depending on your OS.
    var.paths:
      [
        "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache-errors.log",
      ]
```

Let's update our logstash pipeline:

- Rename it from `bin/logstash-9.3.4/config/pipelines/access.conf`
- To `bin/logstash-9.3.4/config/pipelines/apache.conf`

Update `bin/logstash-9.3.4/config/pipelines.yml` to match this update:

```yaml
- pipeline.id: apache_logs
  path.config: "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/apache.conf"
```

## The Pipeline

Update `bin/logstash-9.3.4/config/pipelines/apache.conf`:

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

Of importance to us is this new section:

- We've copied over most of this and adapt it from the ingest pipeline in
  - `bin/filebeat-9.3.4/module/apache/error/ingest/pipeline.yml`
- We create a new pattern called `APACHE_TIME`

```conf
else if [event][dataset] == "apache.error" {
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
```

## Let's try it out

Start the services:

- Start ElasticSearch/Kibana
- Start Logstash
- Start Filebeat

Open kibana.

- In the apache dashboard, you should see:
- Ensure the dates are for `Sep 1, 2017 @ 00:00:00.000` to `Sep 30, 2017 @ 23:59:59.000`

![dashboard](media/48-1-error-logs-dashboard.webp)

You could click on the left most `>` icon to expand a table row and view its raw data:
![expand table](media/48-2-expand-table.webp)
