## environment.properties

PSTL's `environment.properties` can be used to configure common variables for reuse within job definitions. Often times there is considerable reuse of infrastructure settings, for example, the bootstrap servers to use when connecting to an [Apacke Kafka][2] cluster. These environment specific settings can be references as environment variables from job definitions. The values defined in `environment.properties` will be dynamically replaced into the job definition at runtime. This allows administrators and users to work together so the same job definition can be used across multiple environments (e.g., dev, qa, prod) without modifying the job definition.

Please refer to the [Java Properties File Format][3] for documentation on valid formats, escape sequences, etc.

Consider the following job definition:

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'kafka.bootstrap.servers'='${env:KAFKA}'
);
~~~

In our development environment.properties, we may have the following:

~~~bash
KAFKA=kafka.dev.acme.com:9092
~~~

And in our production environment.properties, we may have the following:

~~~bash
KAFKA=kafka.acme.com:9092
~~~

We can reuse the same job definition across development and production environments, and the correct bootstrap servers will be replaced at runtime.

## log4j.properties

PSTL shares the same underlying logging infrastructure as [Apache Spark][1]. PSTL's `log4j.properties` allows configuring the [Log4j][4] logger(s). By modifying PSTL's `log4j.properties` you can change nearly anything about the logging behavior of each PSTL job. If you are not familiar with configuring Log4j, please refer to the [Log4j Documentation][4].

## pstl.conf

## pstl-env.sh

PSTL environment variables can be configured in `pstl-env.sh`. After installing PSTL, you will typically want to specify at least `SPARK_HOME` in `pstl-env.sh`. While users can specify the `--spark-home` command line argument when deploying jobs, it is tedious. If you are familiar with [Apache Spark][1], you are probably already familiar with the purpose of the `SPARK_HOME` environment variable. If not, `SPARK_HOME` is nothing more than a path to the base directory of an Apache Spark installation. By setting `SPARK_HOME` in `pstl-env.sh`, you are providing necessary information for PSTL to launch jobs.

## spark.properties

PSTL's `spark.properties` allow administrators to configure [Apache Spark][1] settings for all PSTL jobs. While PSTL attempts to 

Please refer to the [Java Properties File Format][3] for documentation on valid formats, escape sequences, etc.

[1]: https://spark.apache.org/
[2]: https://kafka.apache.org/documentation/
[3]: https://docs.oracle.com/cd/E23095_01/Platform.93/ATGProgGuide/html/s0204propertiesfileformat01.html
[4]: https://logging.apache.org/log4j/1.2/manual.html