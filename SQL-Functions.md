_Submit a [feature request][feature-request] if there are additional SQL functions you would like._

---

PSTL is built with [Apache Spark][apache-spark], which comes with a comprehensive set of [SQL functions][apache-spark-sql-functions]. However, PSTL provides additional SQL functions in an attempt to improve user productivity when defining non-trivial jobs. Listed below are additional SQL functions provided by PSTL for use within your job definitions.

## from_avro

Converts avro encoded bytes to a struct, based on the provided avro schema. Users can provide their avro schema using a variety of options:

TODO: cross link supported mappings / data types

| option | description |
| ------ | ----------- |
| `schema.class` | Specifies a fully qualified class name of an avro generated class to read the avro schema from. Users must ensure the avro class is available at runtime by pre-distributing jars with their avro classes, or adding the jars with their avro classes at runtime. |
| `schema.file` | Avro schema should be read from the file specified at `schema.file`. When using `schema.file`, `from_avro` will only attempt to load the file by searching for the file on the driver. If `schema.file` is relative, the driver's working directory will be searched first. If `schema.file` is not found in the driver's working directory, Spark's file server will be searched. |
| `schema.literal` | Avro schema should be read as a JSON schema from this argument. |
| `schema.uri` | Avro schema should be read from the file specified at `schema.uri`. When using `schema.uri`, `from_avro` will attempt to load the file using HDFS' FileContext (or FileSystem if FileContext is not available). This means you can specify URIs such as `hdfs:///`, `s3:///`, etc. assuming the underlying Hadoop configurations are properly set for the schema. |

`schema.class`:

~~~sql
SELECT from_avro(bytesCol, map('schema.class', 'com.acme.avro.Product'));
~~~

`schema.file`:

~~~sql
SELECT from_avro(bytesCol, map('schema.file', 'product.avsc'));
~~~

`schema.literal`:

~~~sql
SELECT from_avro(bytesCol, map('schema.literal', '{"type":"record","name":"Product","namespace":"com.acme.avro","fields":[...]}'));
~~~

`schema.uri`:

~~~sql
SELECT from_avro(bytesCol, map('schema.uri', 'hdfs:///path/to/schemas/product.avsc'));
~~~

[apache-spark]: http://spark.apache.org/
[apache-spark-sql-functions]: https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/functions.html

[feature-request]: https://github.com/GDCS-DCI/PSTL/issues/new?labels=feature-request