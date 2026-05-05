# Evaluation of Modules

Filebeat modules

- Using modules with Logstash requries additional configuration
- Reduces simplicity and convenience, but increases flexibility
- In some cases, you save a lot of configuration with modules
  - For example, the `elasticsearch` modules is a pain to configure manually
- Automatically benefit from boilerplate configuration
- Reduce the risk of mistakes (e.g. forgetting to handle some scenarios)
  - The guys who've done filebeat have battle-tested their configs
- Make use of modules as much as possible
- Configure manual inputs when a suitable module is not available
- Prefer either using modules, or not using modules at all; a combination is harder to maintain
