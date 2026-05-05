# More multiline options

`timeout` option

- Specifies the timeout after which Filebeat will flush multiline events to the configured input
- Filebeat doesn't know when new lines are added to files
- The default value for the option is 5 seconds
- Correspnds to Logstash's `auth_flush_interval` option

`flush_pattern` option

- When a line matches the pattern, the event will be flushed
- Use the `pattern` option to match the first line, and the `flush_pattern` option to match the last line
- Useful if you know what the last lines of events look like

```
Log file

----- BEGIN EVENT -----
This is the first line of the event content.
And this is the second.
----- END EVENT -----


Filebeat configuration

multiline.pattern: '----- BEGIN EVENT -----'
multiline.negate: true
multiline.match: after
multiline.flush_pattern: '----- END EVENT -----'
```

`max_lines` option

- Rarely usefl, but now you know that it exists...
- Specifies the maximum number of lines an event may span
- Any lines after this number, are discarded
- The default value is `500`
