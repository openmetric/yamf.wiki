# Components

There are two major components in YAMF, Task Scheduler and Task Executor.

Task Scheduler parses rules, and generates `Task`s at rule-specific given interval. `Task`s are published to an MQ, and consumed by Task Executor. There could be many instances of Task Executors. A Task Executor receives `Task` from MQ, and execute it (usually does a graphite query and compare result with configured threshold), and emits `Event`s based on execution results.

There is also an Direct Event Receiver, which listens and accepts for external events (e.g. snmptrap message), convert the events into unified `Event` format and emits like how Task Executor does.

As dependency, an MQ and SQL server is needed. SQL server is used for storing rules.

# Glossaries

## `Task`

```go
type Task struct {
    // type of the task, currently only "graphite" is planned
    //   * graphite: performs a graphite render query and check the response data
    Type string

    // if type is graphite, ``Graphite`` is detail of the query and threshold
    GraphiteTask GraphiteTask

    // when an executor fetches a task, it should check if current time is beyond ``Expiration``,
    // if the task is expired, it means there is no meaning to do this task anymore, and probably
    // another task has already been scheduled, the executor should skip this.
    Expiration time.Time

    // the max time should an executor spend on executing this task. The task may be stuck at querying
    // graphite api, and executor should not dead waiting, and abort the task on timeout.
    Timeout time.Duration

    // Description of the Rule (which generated this Task)
    Description string

    // RuleID of the Rule which generated  this Task, it is useless for the task, but can be passed in ``Event``,
    // and ``Event``s' consumer may found it useful.
    RuleID int
}
```