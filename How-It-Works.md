_The specifics of deploying a job are reserved for the [Job Launching Guide](Job-Launching)._

---

Once a job is launched, the provided job definition is parsed and prepared for execution. We will carry on with our example job definition from the [Getting Started Guide](Getting-Started):

~~~sql
CREATE STREAM foo
FROM SOCKET
OPTIONS(
  'host'='localhost',
  'port'='9090'
);

CREATE TEMPORARY VIEW bar AS
SELECT
  upper(value)
FROM foo
WHERE value LIKE 'a%';

SAVE STREAM bar
TO CONSOLE;
~~~

Each SQL statement will be parsed into a corresponding logical plan in the exact same order they are specified in the job definition. At this point in time, no SQL statement has actually executed. Based on the current job definition, we would end up with the following after the initial parse:

| statement_index | statement_sql | statement_plan |
| --------------- | ------------- | -------------- |
| 0 | `CREATE STREAM foo FROM SOCKET OPTIONS('host'='localhost', 'port'='9090')` | CreateStreamFromCommand |
| 1 | `CREATE TEMPORARY VIEW bar AS SELECT upper(value) FROM foo WHERE value LIKE 'a%'` | CreateViewCommand |
| 2 | `SAVE STREAM bar TO CONSOLE` | SaveStreamToCommand |  

If a specific SQL statement is syntactically invalid, etc. the job will fail at this point in time. Typically, this indicates the Spark driver will fail as well. If this type of behavior is not desirable at runtime, you should investigate our [Maven Plugin](Maven-Plugin) which enables syntax validation, etc. as part of your build process.

Once logical plans have been parsed from the job definition, they are sorted into the following two buckets:

* Dependencies
* Streaming Queries

Dependencies are SQL statements which do not result in physical actions being executed. Streaming queries are derived from `SAVE STREAM` SQL statements. Unlike dependencies, streaming queries are the physical action to execute. We classify SQL statements this way, because dependencies are analyzed and invoked before streaming queries. This ensures we can detect any runtime issues with the dependencies before job execution begins. To illustrate this, consider the following example:

~~~sql
CREATE STREAM foo
FROM JSON;

SAVE STREAM foo
TO CONSOLE;

CREATE TEMPORARY VIEW bar AS
SELECT * FROM foo;

SAVE STREAM bar
TO CONSOLE;
~~~

The above example does not provide required options for the SQL statement `CREATE STREAM foo`. Validation of required options does not occur until we actually invoke the underlying logical plan. Since required options are missing, both the `SAVE STREAM foo` and `SAVE STREAM bar` streaming queries would fail if we attempted to execute them.

By bucketing dependencies vs. streaming queries we improve our ability to fail fast during a job deploy for non-syntactical issues. Delaying execution of streaming queries in aggregate until all dependencies have executed also allows us to concurrently bring all streaming queries in the job definition online rather than starting them sequentially. The current implementation starts streaming queries sequentially, but this design decision allows us to improve this in the future.

### Job Guardian

The [JobGuardian][PSTL-job-guardian] serves two important roles within each Spark driver. When any piece of code wishes to send a message to a specific job, the job guardian appropriately routes the message on the user's behalf (e.g., the user doesn't need a strong reference to the job). More importantly, the job guardian reacts to unhandled errors, acting as an emergency bulkhead for unexpected failures.

The job guardian routes messages to a specific [JobDaemon][PSTL-job-daemon] based on simple, consistent criteria. If a user wishes to interact with a job, they send a [JobMessage][PSTL-job-message] to the [JobGuardian][PSTL-job-guardian]. Each job message acts as an envelope, containing a reference to the job's unique identifier, as well as the literal message to send to the job. The job guardian unpacks this envelope, detects the location of a specific job daemon based on the job's unique identifier, and forwards the literal message to the job daemon.

To help protect the stability of the system, the job guardian also provides an emergency bulkhead for unexpected failures. Certain failures are transient in nature and can typically be resolved by retrying with [exponential backoff](#exponential-backoff). However, certain failures are consistent and will continue regardless of whether or not we retry a certain operation. In these cases, job guardian will protect the state of the system by shutting down the Spark driver. When the job guardian shuts down the Spark driver, it makes a best effort to stop all jobs cleanly before exiting. The following table details the job guardian's behavior based on the type of failure:

| exception_type | retry_or_shutdown | notes |
| -------------- | ----------------- | ----- |
| AnalysisException | shutdown | An `AnalysisException` is typically thrown when a SQL statement is invalid. The job guardian shuts down in these cases as a paranoid safety net. This should rarely, if ever, occur in practice due to how a [job session](#job-session) starts. |
| ParseException | shutdown | A `ParseException` is a special type of `AnalysisException`, typically thrown when a SQL statement is invalid and detected while parsing rather than during analysis. The job guardian shuts down in these cases as a paranoid safety net. This should rarely, if ever, occur in practice due to how a [job session](#job-session) starts. |
| Any other exception | retry | All exceptions which are not a `ParseException` or an `AnalysisException` will result in the job guardian allowing the underlying operation to be retried, typically after a period of time based on the configured [exponential backoff](#exponential-backoff) criteria. | 

### Job Daemon

The [JobDaemon][PSTL-job-daemon] is tasked with managing each job definition submitted as part of the job deploy process. The job daemon ensures explicit isolation of each job definition from one another at runtime. This help prevents undesirable, unknown driver-side runtime behavior of one job from impacting another, in cases where the undesirable behavior is not based on contention of an internal, shared Spark driver-side resource. Similarly, the job daemon is tasked with a few additional responsibilities:

* Tracking high level job metrics
* Managing [query daemons](#query-daemon) for each streaming query defined in this job's job definition

## Next Steps

TODO: conclusion content

* [Job Overview](Job-Overview)
* [Job Launching](Job-Launching)

[PSTL-job-daemon]: http://google.com
[PSTL-job-guardian]: http://google.com
[PSTL-job-message]: http://google.com
[PSTL-job-session]: http://google.com

[spark-structured-streaming-guide]: https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html