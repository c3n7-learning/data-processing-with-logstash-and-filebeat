# Tagging events

- You just saw how to use the `fields` option
- Arguably though, there could be a better way to handle this.

Use tags:

- Scroll down to tags and you'll see
- We won't actually explore this though for this course

```yaml
# The tags of the shipper are included in their field with each
# transaction published.
tags: ["service-X", "web-tier"]
```

This though will be added to all events regardless of the module

- This makes sense though, because this field is in our general option

## Summary

- Use the "tags" option to add one or more tags to Filebeat events
- These tags can then be used within the configured output (e.g. Logstash)
- Tags can be used for filtering in Logstash, exactly as with any other tags
- Tags are added to all events, i.e. for all inputs
