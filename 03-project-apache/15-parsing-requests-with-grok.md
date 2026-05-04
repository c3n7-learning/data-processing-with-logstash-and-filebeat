# Parsing Requests with Grok

References

- Grok Patterns: https://github.com/logstash-plugins/logstash-patterns-core
- Grok Documentation: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok

We want to split the string to values that make sense to us

- This would help if we want to output json
- We can use a filter called `grok` for this

![grok intro](media/15-1-grok-intro.webp)

## Syntax:Semantic

Grok uses regex

- We could create our own regex, but there are a number of patterns that we could reuse.
- The format is

```
%{SYNTAX:SEMANTIC}
```

### Syntax

We could reuse patterns from this repo

- https://github.com/logstash-plugins/logstash-patterns-core
- Open the `patterns/ecs-v1/grok-patterns`

You'll see patterns like:

- Each pattern has an identifier

```
USERNAME [a-zA-Z0-9._-]+
USER %{USERNAME}
EMAILLOCALPART [a-zA-Z0-9!#$%&'*+\-/=?^_`{|}~]{1,64}(?:\.[a-zA-Z0-9!#$%&'*+\-/=?^_`{|}~]{1,62}){0,63}
EMAILADDRESS %{EMAILLOCALPART}@%{HOSTNAME}
INT (?:[+-]?(?:[0-9]+))
BASE10NUM (?<![0-9.+-])(?>[+-]?(?:(?:[0-9]+(?:\.[0-9]+)?)|(?:\.[0-9]+)))
NUMBER (?:%{BASE10NUM})
BASE16NUM (?<![0-9A-Fa-f])(?:[+-]?(?:0x)?(?:[0-9A-Fa-f]+))
BASE16FLOAT \b(?<![0-9A-Fa-f.])(?:[+-]?(?:0x)?(?:(?:[0-9A-Fa-f]+(?:\.[0-9A-Fa-f]*)?)|(?:\.[0-9A-Fa-f]+)))\b
```

### Semantic

- This is simply an arbitrary identifier for the matched text
- There's nothing more to it than that

### Examples

Suppose we have this text - `John Doe john@doe.com 32`:

- We can use the `INT` pattern for matching whole numbers
- We also have a pattern called `NUMERIC` that matches decimals as well
- The output will still be a string, but, we could use the data type `int` to do type casting.

![bio data](media/15-2-biodata.webp)

## Hands-On

Edit the `bin/logstash-9.3.4/config/pipelines/pipeline.conf` file:

- We'll use the `grok` plugin
- Under `match`, then we add the key of the field we will be matching on, in our case, this is `message`

What of the value?

- `%{IP:ip_address}`: ip address
- `%{USER:identity}` : identity of the user, if any
- `%{USER:auth}` : name of the user who has authenticated with http basic auth, if any
  - The spaces are important, as our access logs has spaces after each field
  - We've now covered `159.8.124.187 - joe `
- `\[%{HTTPDATE:req_ts}\]` : timestamp of the request
  - We escape the `[]` square brackets, as they are special characters in regex
  - We've now covered `159.8.124.187 - joe [20/Aug/2017:13:22:22 +0200]`
- `\"%{WORD:http_verb}` : http verb
  - We've now covered `159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET`
- `%{URIPATHPARAM:req_path}\"` : request path that may include query parameters
  - We've now covered `159.8.124.187 - joe [20/Aug/2017:13:22:22 +0200] "GET /products/view/123"`
- `%{INT:http_status:int} %{INT:num_bytes:int}` : http status codes and number of bytes
  - We've now covered `159.8.124.187 - joe [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798`

So now our `pipeline.conf` looks like this:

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

filter {
    grok {
        match => {
            "message" => "%{IP:ip_address} %{USER:identity} %{USER:auth} \[%{HTTPDATE:req_ts}\] \"%{WORD:http_verb} %{URIPATHPARAM:req_path}\" %{INT:http_status:int} %{INT:num_bytes:int}"
        }
    }
}

output {
    stdout {
        codec => rubydebug
    }
}
```

Ensure the new pipeline is running. If not, run:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Now test the pipeline using http:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

In logstash's stdout, we see:

```json
{
  "@timestamp": "2026-05-03T07:22:56.894107Z",
  "@version": "1",
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "http_status": 200,
  "req_ts": "20/Aug/2017:13:22:22 +0200",
  "http_verb": "GET",
  "host": {
    "ip": "127.0.0.1"
  },
  "url": {
    "domain": "127.0.0.1",
    "port": 8090,
    "path": "/"
  },
  "ip_address": "159.8.124.187",
  "identity": "-",
  "auth": "-",
  "num_bytes": 12798,
  "req_path": "/products/view/123",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "user_agent": {
    "original": "PostmanRuntime/7.53.0"
  },
  "http": {
    "request": {
      "body": {
        "bytes": "252"
      },
      "mime_type": "text/plain"
    },
    "method": "PUT",
    "version": "HTTP/1.1"
  }
}
```

We have some fields we didn't take care of:

- In particular, the `referral` and `user_agents`
- We could add patterns that take care of this, but we'll explore a "shortcut"
