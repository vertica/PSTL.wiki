## Features

### Schema

The Kafka Source provides a static schema (e.g., user provided schema(s) are ignored). Below is a table of the columns made available on each Kafka Source as well as their corresponding data type:

| column_name | data_type | nullable |
| ----------- | --------- | -------- |
| key | binary | true |
| value | binary | true |
| topic | string | true |
| partition | int | true |
| offset | bigint | true |
| timestamp | timestamp | true |
| timestampType | int | true |

It is an exercise for the reader to coerce `key` or `value` to a more structured format as needed, based on the use case. Fortunately this rarely requires significant effort. Most serialization formats have useful functions for deserializing bytes into a structured or semi-structured format (e.g., avro, json, protobuf, etc).

## Options

### assign

Specifies this Kafka source should only consume data from topic(s) / partition(s) explicitly provided by the user. Must be defined in the following JSON format:

~~~json
{"$topic":[$partitionIdx,...],...}
~~~

_Mutually exclusive with [subscribe](#subscribe) and [subscribePattern](#subscribepattern)._

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'assign'='{"topicA":[0,1],"topicB":[2,4]}'
);
~~~

The above example will process partitions 0 and 1 from topicA, as well as partitions 2 and 4 from topicB.

### failOnDataLoss

Determines whether or not a streaming query should fail if it's possible data has been lost (e.g., topics are deleted, offsets are out of range). It is important to monitor your streaming queries, especially with temporal infrastructure like Kafka. Offsets typically go out of range when Kafka's log cleaner activates. If a specific streaming query can not process data quickly enough it may fall behind the earliest offsets after the log cleaner rolls a log segment.

_Sometimes `failOnDataLoss` may be a false alarm. You can disable it if it is not working as expected based on your use case._

Defaults to `true`.

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'failOnDataLoss'='false'
);
~~~

### kafka.*

TODO: itemize consumer configurations which are not allowed to be configured by the user
TODO: make it obvious kafka.bootstrap.servers ++ (assign, subscribe, subscribePattern) is required to make a kafka source "work" in the simplest sense.

Accepts most consumer config keys, prefixed with `kafka.`. For example, if we wanted to disable CRC checks on our consumers, we would provide `kafka.check.crcs` in the source's options. Feel free to review available consumer configs via [Kafka's ConsumerConfig Javadocs][kafka-consumer-config-javadocs] or the standard [Kafka Documentation][kafka-docs].

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'kafka.bootstrap.servers'='localhost:9092',
  'kafka.check.crcs'='false'
);
~~~

### kafkaConsumer.pollTimeoutMs

Specifies the time, in milliseconds, underlying Kafka consumers will spend waiting in poll if data is not available in the buffer. If 0, returns immediately with any records that are available currently in the buffer. Must not be negative. If not specified, defaults to `spark.network.timeout`. If `spark.network.timeout` is not specified, defaults to 120 seconds.

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'kafkaConsumer.pollTimeoutMs'='1000'
);
~~~

### maxOffsetsPerTrigger

Determines the maximum number of messages a streaming query should process per micro-batch. If this option is specified, we will attempt to create micro-batches containing roughly `maxOffsetsPerTrigger` across all underlying Kafka partitions. In some cases you may find slightly less than `maxOffsetsPerTrigger` or slightly more than `maxOffsetsPerTrigger` messages are being processed per micro-batch. This is by design. Data is not always perfectly balanced across partitions. As a general rule of thumb, we proportionally distribute `maxOffsetsPerTrigger` across all of the underlying Kafka partitions, based on the size of each respective partition. Extremely small partitions are guaranteed a minimum of 1 message per micro-batch so they do not starve.

Defaults to `none` (e.g., each micro-batch processes up to the latest offset for each partition).

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'maxOffsetsPerTrigger'='50'
);
~~~

### startingOffsets

Specifies which Kafka offsets should be used when this streaming query is first instantiated. This only applies when a new streaming query is started, resuming an existing streaming query will always pick up from where the query left off. The user can provide a variety of values for this option:

* If `earliest` is provided, the earliest offsets of each partition will be used as the starting point for this streaming query
* If `latest` is provided, the latest offsets of each partition will be used as the starting point for this streaming query
* If JSON is provided, the specific offsets for each partition will be used as the starting point for this streaming query. Below is an example of specifying specific offsets via JSON. The user can specify `-1` for a partition if they would like to start from latest offsets for that partition. The user can specify `-2` for a partition if they would like to start from earliest offsets for that partition.

~~~json
{"topicA":{"0":23,"1":-1},"topicB":{"0":-2}}
~~~

In the above example:

* topicA, partition 0 would start from offset 23
* topicA, partition 1 would start from the latest offset for partition 1
* topicB, partition 0 would start from the earliest offset for partition 0

Defaults to `latest`.

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'startingOffsets'='earliest'
);
~~~

### subscribe

A comma-separated list of topics this Kafka source should consume data from. 

_Mutually exclusive with [assign](#assign) and [subscribePattern](#subscribepattern)._

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'subscribe'='topicA'
);
~~~

### subscribePattern

A java regex used to determine which topics this Kafka source should consume data from. If topics are added at runtime which match this regex, the new topics will automatically be picked up for processing in the micro-batch following topic creation (assuming it has messages available for processing). If topics are deleted at runtime which previously matched this regex, the deleted topics will fall out from processing.

_Mutually exclusive with [assign](#assign) and [subscribe](#subscribe)._

_If you are not familiar with defining java regular expressions, you should review the [Java Pattern Documentation][java-pattern-docs] and test your regex thoroughly. The underlying java regex is compiled without any regex flags._

~~~sql
CREATE STREAM foo
FROM KAFKA
OPTIONS(
  'subscribePattern'='^a.*'
);
~~~

The above example would create a Kafka source which processes data from all topics which begin with `a`.

[java-pattern-docs]: https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html
[kafka-docs]: https://kafka.apache.org/documentation
[kafka-timestamp-type]: 
[kafka-consumer-config-javadocs]: https://kafka.apache.org/0102/javadoc/index.html?org/apache/kafka/clients/consumer/ConsumerConfig.html
[spark-structured-streaming-kafka]: https://spark.apache.org/docs/latest/structured-streaming-kafka-integration.html