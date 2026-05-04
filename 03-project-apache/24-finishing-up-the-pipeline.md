# Finishing Up the Piepline

Our current parsed object looks like:

```json
{
  "@version": "1",
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "ua": {
    "os": { "name": "iOS", "version": "11.0", "full": "iOS 11.0" },
    "name": "Mobile Safari",
    "version": "11.0",
    "device": { "name": "iPhone" }
  },
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": { "body": { "bytes": "252" }, "mime_type": "text/plain" }
  },
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "response": 200,
  "@timestamp": "2017-08-20T11:22:22.000Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "geoip": {
    "latitude": 48.9012,
    "continent_code": "EU",
    "location": { "lon": 2.3072, "lat": 48.9012 },
    "longitude": 2.3072,
    "city_name": "Clichy",
    "timezone": "Europe/Paris",
    "ip": "159.8.124.187",
    "country_name": "France",
    "region_name": "Hauts-de-Seine",
    "region_code": "92",
    "country_code3": "FR",
    "country_code2": "FR"
  },
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "url": { "domain": "127.0.0.1", "path": "/", "port": 8090 },
  "ident": "-",
  "referrer": "https://example.com/products",
  "auth": "-",
  "verb": "GET",
  "agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1",
  "bytes": 12798,
  "host": { "ip": "127.0.0.1" },
  "type": "access"
}
```

## Cleaning up

- Let's remove `@version`, `url` and `host` fields

```conf
mutate {
    remove_field => [ "url", "@version", "host" ]
}
```

We also want to filter out some requests depending on the request path and user agents

- This includes requests to `administrative` pages
  ```
  # Admin pages
  if [request] =~ /^\/admin\// {
      drop { }
  }
  ```
- Requests to static files (`.js`, `.css`, etc)

  ```
  # Admin pages
  if [request] =~ /^\/admin\// {
      drop { }
  }

  # Static fields
  if [request] =~ /^\/js\//
      or [request] =~ /^\/css\//
      or [request] in [ "/robots.txt", "/favicon.ico" ] {
      drop {}
  }
  ```

- Requests by crawlers, spiders and such
  - We could use conditional statements, but it could get pain
  - This must be placed after the useragent plugin
  ```conf
  # Crawlers
  if [ua][device] == "Spider" {
      drop { }
  }
  ```

## Test it out

Ensure the pipeline is running. If not, run:

```shell
bin/logstash -f config/pipelines/pipeline.conf --config.reload.automatic
```

Now test the pipeline using http:

- Send this from Postman
- Ensure `Content-Type` is `text/plain`
- URL: `http://127.0.0.1:8090`

```
159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] "GET /products/view/123" 200 12798 "https://example.com/products" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1"
```

We get:

```json
{
  "message": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\"",
  "ua": {
    "os": { "name": "iOS", "version": "11.0", "full": "iOS 11.0" },
    "name": "Mobile Safari",
    "version": "11.0",
    "device": { "name": "iPhone" }
  },
  "http": {
    "version": "HTTP/1.1",
    "method": "PUT",
    "request": { "body": { "bytes": "252" }, "mime_type": "text/plain" }
  },
  "user_agent": { "original": "PostmanRuntime/7.53.0" },
  "response": 200,
  "@timestamp": "2017-08-20T11:22:22.000Z",
  "clientip": "159.8.124.187",
  "request": "/products/view/123",
  "geoip": {
    "latitude": 48.9012,
    "continent_code": "EU",
    "location": { "lon": 2.3072, "lat": 48.9012 },
    "longitude": 2.3072,
    "city_name": "Clichy",
    "timezone": "Europe/Paris",
    "ip": "159.8.124.187",
    "country_name": "France",
    "region_name": "Hauts-de-Seine",
    "region_code": "92",
    "country_code3": "FR",
    "country_code2": "FR"
  },
  "event": {
    "original": "159.8.124.187 - - [20/Aug/2017:13:22:22 +0200] \"GET /products/view/123\" 200 12798 \"https://example.com/products\" \"Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1\""
  },
  "ident": "-",
  "referrer": "https://example.com/products",
  "auth": "-",
  "verb": "GET",
  "agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_0 like Mac OS X) AppleWebKit/604.1.34 (KHTML, like Gecko) Version/11.0 Mobile/15A5341f Safari/604.1",
  "bytes": 12798,
  "type": "access"
}
```
