# Automatic Config Reload & File Input

`apache_access.log`:

- Download `https://github.com/codingexplained/data-processing-with-logstash/blob/master/data/apache_access.log`
- Save it to/on: `bin/logstash-9.3.4/event-data/apache_access.log`
  - You could place it wherever you want

## Automatic Config Reload

Update the file `bin/logstash-9.3.4/config/pipelines/pipeline.conf`:

- Listens from `stdin` and outputs to `stdout`

```conf
input {
    stdin { }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

Start up logstash:

- To instruct logstash to automatically reload the config, add the `--config.reload.automatic` flag

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Let's now update `bin/logstash-9.3.4/config/pipelines/pipeline.conf`:

- We want to read from the file we downloaded earlier (`apache_access.log`)
- We will use the `file` plugin and pass the absolute path.

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

You will see:

- This is because the `stdin` plugin does not support automatic reloading

```
[2026-05-03T07:49:11,845][ERROR][logstash.agent] Failed to execute action {:id=>:main, :action_type=>LogStash::ConvergeResult::FailedAction, :message=>"Cannot reload pipeline, because the existing pipeline is not reloadable", :backtrace=>nil}
[2026-05-03T07:49:14,847][ERROR][logstash.agent] Failed to execute action {:id=>:main, :action_type=>LogStash::ConvergeResult::FailedAction, :message=>"Cannot reload pipeline, because the existing pipeline is not reloadable", :backtrace=>nil}
[2026-05-03T07:49:17,843][ERROR][logstash.agent] Failed to execute action {:id=>:main, :action_type=>LogStash::ConvergeResult::FailedAction, :message=>"Cannot reload pipeline, because the existing pipeline is not reloadable", :backtrace=>nil}
```

Just restart logstash:

- `CTRL` + `C` and then:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Note how no events were processed from the file

- By default, the `file` plugin watches for new changes from the end of the file

```
[2026-05-03T07:50:52,681][INFO ][filewatch.observingtail  ][main][ae0971cf68123c3ba7a7ed283b3663d26556db83d732bd54338332b998345b36] START, creating Discoverer, Watch with file and sincedb collections
[2026-05-03T07:50:52,694][INFO ][logstash.agent] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
```

We can change this by adding `start_position`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
        start_position => "beginning"
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

You'll see that logstash automatically restarts on saving `pipelines.conf`, but no events are processed from the file:

- This is because logstash tracks the current position in the files it watches
- Logstash tracks the byteset offset indicating which parts of the file it has already processed
- This helps avoid processing the same events multiple times
- This also means the `start_position => beginning` flag only works when logstash encounters the file, and not the subsequent times.
  - This is because Logstash by default keeps this "memory" in RAM
  - When we stop logstash, this is saved to file

To flush this cache:

1. Stop logstash (`CTRL` + `C`)
2. Show files in `bin/logstash-9.3.4/data/plugins/inputs/file`
   ```shell
   cd bin/logstash-9.3.4/data/plugins/inputs/file
   ```
3. List all files in that directory

   ```shell
   $ ls -la

   total 8
   drwxr-xr-x@ 3 timothy.karani  249513901   96 May  3 08:00 .
   drwxr-xr-x@ 3 timothy.karani  249513901   96 May  3 07:50 ..
   -rw-r--r--@ 1 timothy.karani  249513901  167 May  3 08:00 .sincedb_a2654a8ea1c09d51b7bf8447b8347ac8
   ```

4. `cat` contents of the `.sincedb` file

   ```shell
   $ cat .sincedb_a2654a8ea1c09d51b7bf8447b8347ac8

   107169757 1 16 270 1777784285.600417 /Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/config/pipelines/pipeline.conf
   ```

   - `1777784285.600417` is the byte offset. This is how logstash knows where to read from

5. Delete the files
   ```shell
   rm .sincedb_*
   ```

Start logstash:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

- Now you'll see the events:

```
{
  "message" => "196.141.62.136 - - [20/Sep/2017:17:31:02 +0200] \"GET /products/view/abc HTTP/1.1\" 500 6289 \"-\" \"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36\"",
  "@version" => "1",
  "@timestamp" => 2026-05-03T05:06:31.702830Z,
  "log" => {
    "file" => {
      "path" => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
    }
  },
  "event" => {
    "original" => "196.141.62.136 - - [20/Sep/2017:17:31:02 +0200] \"GET /products/view/abc HTTP/1.1\" 500 6289 \"-\" \"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36\""
  },
    "host" => {
    "name" => "Nvs-MacBook-Pro.local"
  }
}
```

- If you restart logstash, you'll see that no new events are processed (because of `.sincedb`)

Let's add a new event to the access logs:

```shell
echo '184.252.168.229 - - [20/Sep/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36"' >> event-data/apache_access.log
```

In logstash's stdout, you will see:

- The byteset in `sincedb` is also updated

```json
{
  "message": "91.59.108.75 - - [20/Sep/2017:20:11:43 +0200] \"GET /favicon.ico HTTP/1.1\" 200 7581 \"https://codingexplained.com/products/view/863\" \"Mozilla/5.0 (Windows NT 6.1; WOW64; rv:45.0) Gecko/20100101 Firefox/45.0\"184.252.168.229 - - [20/Sep/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36\"",
  "host": {
    "name": "Nvs-MacBook-Pro.local"
  },
  "log": {
    "file": {
      "path": "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
    }
  },
  "@timestamp": "2026-05-03T05:11:35.113668Z",
  "event": {
    "original": "91.59.108.75 - - [20/Sep/2017:20:11:43 +0200] \"GET /favicon.ico HTTP/1.1\" 200 7581 \"https://codingexplained.com/products/view/863\" \"Mozilla/5.0 (Windows NT 6.1; WOW64; rv:45.0) Gecko/20100101 Firefox/45.0\"184.252.168.229 - - [20/Sep/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.90 Safari/537.36\""
  },
  "@version": "1"
}
```

## This is painful though, HTTP save us!

- Let's allow the `http` input file

In `bin/logstash-9.3.4/config/pipelines/pipeline.conf`:

```conf
input {
    file {
        path => "/Users/timothy.karani/Documents/c3n7/data-processing-with-logstash-and-filebeat/bin/logstash-9.3.4/event-data/apache_access.log"
        start_position => "beginning"
    }

    http {
        host => "127.0.0.1"
        port => 8090
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

On saving the file you'll see the logstash instance restart automatically

- By default, with automatic config reloading ,logstash checks the config file every 3 seconds, but this can be configured

What happens when we reload a config file?

![automatic config reloading](media/14-auto-config-reloading.webp)

### Test out HTTP

- In PostMan, send this raw text

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

- In Logstash's stdout, you'll see:

```json
{
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "host": {
    "ip": "127.0.0.1"
  },
  "tags": ["_jsonparsefailure"],
  "url": {
    "domain": "127.0.0.1",
    "path": "/",
    "port": 8090
  },
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "application/json"
    }
  },
  "@timestamp": "2026-05-03T05:20:11.051910Z",
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "@version": "1"
}
```
