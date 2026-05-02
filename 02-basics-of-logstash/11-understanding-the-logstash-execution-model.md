# Understanding the Logstash execution model

1. Each input runs in its own thread, to prevent blocking.
   - Thus multiple events are handled concurrently
2. After receiving an event and potentially applying a codec, the inputs send the event to a work queue
3. Logstash uses `pipeline` workers or `batches` to perform the rest

![pipelines](media/11-1-pipelines.webp)

- Each pipeline worker runs in its own thread
- Events are processed in batches, to increase the throughput
  - This configured by `batch size` and `batch delay`.
  - If the batch_size is reached, the events are processed or,
  - If the batch delay is reached, the current events are processed even if the `batch_size` has not been met.

Why batches?

- Some code has to be executed for each batch.
  - Instead of running this code 100 times for 100 events, better to run the code once for one batch
- Throughput:
  - If the output was elasticsearch, we don't want to send 100 HTTP calls
- The default batch size/delay will work for most people, but can be overriden

Concurrency:

- How many workers does lgostash start?
- Logstash examines the number of CPU cores, then starts a number of workers based on that.
- e.g. won't make sense to start 5 workers on a server with 2 cores. Won't make sense
  - Inversly, won't make sense to start 5 workers on a server with 10 cores.
- You could configure a fixed set of workers if you wished as well

Qeueus:

- Logstash uses queues within each pipeline as well
- More specifically between the stages
  - e.g. between filters and outputs
- This is to buffer events that have completed one stage and waiting for the next one.
- Why would we want to now this information?
  - Logstash uses in-memory queues by default
  - If Logstash crashes for whatever reason, the data in those queues is lost
  - This is extremely rare though, and could occur if dealing with high volume of events
- You could change queues to use disk instead of memory
  - This helps mitigate the memory-loss risk
  - We usually won't need this
  - But if we don't want to lose events in case of crashes, we could explore it
