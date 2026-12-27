### Where to start reading

**[payconductor](https://github.com/CardozoJavier/payconductor)**: a payment platform, in progress
- **Problem:** when a Kafka message fails, you need to trace it without writing payment data to the logs.
- **Solution:** log its position, size and a keyed digest, never its content.
- **Read:** [the spec](https://github.com/CardozoJavier/payconductor/blob/HEAD/specs/001-dlq-safe-logging/spec.md), then [the consumer](https://github.com/CardozoJavier/payconductor/blob/HEAD/kafka-pipeline/src/main/java/io/payconductor/pipeline/infrastructure/dlq/DeadLetterQueueConsumer.java).

**[keel](https://github.com/CardozoJavier/keel)**: a Claude Code plugin that turns a feature description into tested local commits
- **Problem:** coding agents drift from the spec and write tests that pass without proving anything.
- **Solution:** I approve the spec and the design. Each test has to fail before the code is written, and mutation testing on the changed lines finds what the tests miss.

**Next:** a double-entry ledger that keeps balances correct under retries and concurrent requests.
