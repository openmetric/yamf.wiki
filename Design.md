# Components

There are two major components in YAMF, Task Scheduler and Task Executor.

Task Scheduler parses rules, and generates `Task`s at rule-specific given interval. `Task`s are published to an MQ, and consumed by Task Executor. There could be many instances of Task Executors. A Task Executor receives `Task` from MQ, and execute it (usually does a graphite query and compare result with configured threshold), and emits `Event`s based on execution results.

There is also an Direct Event Receiver, which listens and accepts for external events (e.g. snmptrap message), convert the events into unified `Event` format and emits like how Task Executor does.

As dependency, an MQ and SQL server is needed. SQL server is used for storing rules.