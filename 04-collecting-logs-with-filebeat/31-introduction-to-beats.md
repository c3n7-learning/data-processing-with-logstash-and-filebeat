# Introduction to Beats

- We previously used the `file` input plugin to read from files
- There's a better way, using `beats`

What is beats?

- `beats` is a collection of data shippers that can parse data and send it to an output of your choice

Examples

- `filebeat`: reads log files and sends the output to a a destination of your choice
  - Ships with modules for popular services
  - It can collect logs from Nginx, MySQL, PostgreSQL and more
- `metricbeat`: collects system-level and/or service-level metrics
  - Ships with modules for popular services
  - It can collect logs from Nginx, MySQL, PostgreSQL and more
  - The popular modules also ship with kibana visualizations
- And more! https://www.elastic.co/beats

![beats](media/31-1-beats.webp)

Why is using beats better

- You let `logstash` listen to events from `beats` over the network
- `logstash` then processes these events
- So we separate concerns, and `logstash` no longer has to care about where the data is coming from
- Also, `logstash` ideally should not be running on the same server as a web server
- In a case of multiple web-servers, we don't want logstash instances in each server

## Summary

- Beats is a collection of light-weight data shippers
- They are installed on servers and send data to outputs
- The most commonly used Beats are Filebeat and Metricbeat
- Modules reduce configuration and provide Kibana dashboards
- Sending data over the network has numerous advantages
