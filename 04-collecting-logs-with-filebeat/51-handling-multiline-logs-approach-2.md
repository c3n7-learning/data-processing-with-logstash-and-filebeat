# Handling Multiline logs - approach #2

- This approach is harder, and not necessarily better
- We will explore the combinations of `negate` and `match`, and also see the limitations of filebeat.

Update it:

- Let's match the first line of each trace: `negate: true`

| Setting for negate | Setting for match | Result                                                                                            | Example pattern: ^b                          |
| ------------------ | ----------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| false              | after             | Consecutive lines that match the pattern are appended to the previous line that doesn't match.    | a<br>b } abb<br>b<br> <br>c<br>b } cbb<br>b  |
| false              | before            | Consecutive lines that match the pattern are prepended to the next line that doesn't match.       | b<br>b } bba<br>a<br> <br> b<br>b } bbc<br>c |
| true               | after             | Consecutive lines that don't match the pattern are appended to the previous line that does match. | b<br>a } bac<br>c<br> <br>b<br>d } bde<br>e  |
| true               | before            | Consecutive lines that don't match the pattern are prepended to the next line that does match.    | a<br>c } acb<br>b<br> <br>d<br>e } deb<br>b  |

How do we match the first line though? Previously we used `CATALINA_DATESTAMP`

- Filebeat does **not** match `grok` patterns
- Developers have said that this is for performance reasons
- So now we have to adapt it to our reasons.
  - Filebeat uses the Golang compatible RegEx

Our `filebeat.yml`:

```yaml
parsers:
  - multiline:
      type: pattern
      # The regexp Pattern that has to be matched. The example pattern matches all lines starting with [
      pattern: '^\b(?:[Jj]an(?:uary|uar)?|[Ff]eb(?:ruary|ruar)?|[Mm](?:a|ä)?r(?:ch|z)?|[Aa]pr(?:il)?|[Mm]a(?:y|i)?|[Jj]un(?:e|i)?|[Jj]ul(?:y)?|[Aa]ug(?:ust)?|[Ss]ep(?:tember)?|[Oo](?:c|k)?t(?:ober)?|[Nn]ov(?:ember)?|[Dd]e(?:c|z)(?:ember)?)\b (?:(?:0[1-9])|(?:[12][0-9])|(?:3[01])|[1-9]), 20(\d\d){1,2} (?:2[0123]|[01]?[0-9]):?(?:[0-5][0-9])(?::?(?:(?:[0-5]?[0-9]|60)(?:[:.,][0-9]+)?)) (?:AM|PM)'

      # Defines if the pattern set under the pattern setting should be negated or not. Default is false.
      negate: true

      # Match can be set to "after" or "before". It is used to define if lines should be appended to a pattern
      # that was (not) matched before or after or as long as a pattern is not matched based on negate.
      # Note: After is the equivalent to previous and before is the equivalent to next in Logstash
      match: after
```

Start filebeat:

```shell
rm data/registry/filebeat/log.json && ./filebeat -e
```

## Summary

- Grok is not supported by Filebeat
- Using the `negate` option may or may not complete the setup.
