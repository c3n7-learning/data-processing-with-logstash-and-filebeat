# Approaches for handling multiple log types

- Earlier in the course, we saw how to start multiple Logstash pipelines when dealing with multiple logs
- This allowed us to separate concerns for access and error logs
- When using `beats` though, we can't start multiple pipelines all listening to the same port. Port conflicts will mess us up
  - We can't have two inputs/processes listening to the same port

![multiple pipelines](media/47-1-multiple-pipelines-error.webp)

What if we change the port?

- What if each input has its own port?
- We'll technically, filebeat can load balance between multiple logstash endpoints
- However, all events would be sent across all the load-balanced ports
  - So, we'd still have to do complex filters at the Logstash level
- Multiple logstash endpoints should ideally only be used for redundancy and load-balancing

Multiple outputs

- Each instance of filebeat is limited to only one output

What we can do:

1. Start multiple instances of filebeat
   - We however would have to manage, maintain and update several installations of Filebeat

![multiple filebeat](media/47-2-multiple-filebeat.webp)

2. Send data to a single pipeline
   - But now our `access.conf` will get complex as it tries to handle multiple event types
   - This makes us unable to configure Logstash differently for different types of events
   - Also, lots of events will be passing through one pipeline.
     - If you're not working with many events, maybe you won't care

![single pipeline](media/47-3-single-pipeline.webp)

What works?

- It depends
- Choose either of the two depending on your needs

## Summary

- Multiple logstash pipelines cannot bind to the same port
- A filebeat isntance can only send data to a single output
- To send data to multiple Logstash pipelines, we need to run several Filebeat instances, with different output configurations.
- Sending different events to a Logstash pipeline, increases its complexity, and decreases the scalability
