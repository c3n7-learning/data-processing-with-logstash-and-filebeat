# What we will build

Access/Error logs

- We will modify the pipelines from the previous section to use `filebeat`
- This will be for both `access` and `error` logs
- We'll at first output both to `stdout`
- Then we'll explore how to output to `elasticsearch` and `kibana`
  - This gives us access to cool dashboards

Application Errors:

- This includes multiline events, which will be a good exercise
