**WARNING**: The Socket Source will not work in production applications due to multiple reasons, including no support for fault recovery and keeping all of the text read in memory forever.

---

The Socket Source reads text lines through a TCP socket, designed only for tutorials and debugging.

## Features

### Schema

The Socket Source provides a static schema (e.g., user provided schema(s) are ignored). Below is a table of the columns made available on each Socket Source as well as their corresponding data type:

| column_name | data_type | nullable |
| ----------- | --------- | -------- |
| value | string | true |

When [includeTimestamp](#includetimestamp) is true, the schema will include a `timestamp` column as seen below:

| column_name | data_type | nullable |
| ----------- | --------- | -------- |
| value | string | true |
| timestamp | timestamp | true |

## Options

### host

The host to use (e.g., listen on) when creating the TCP socket. Must be a host the driver can reasonably bind to (e.g., localhost, etc).

**Must be specified, no default.**

~~~sql
CREATE STREAM foo
FROM SOCKET
OPTIONS(
  'host'='localhost'
);
~~~

### includeTimestamp

Whether or not the source should include a timestamp column, based on receipt time for each line of text received by the TCP socket. See [schema](#schema) for additional details.

Defaults to `false`.

~~~sql
CREATE STREAM foo
FROM SOCKET
OPTIONS(
  'includeTimestamp'='true'
);
~~~

### port

The port to use (e.g., listen on) when creating the TCP socket. Must be a port the driver can reasonably bind to (e.g., not in use, etc).

**Must be specified, no default.**

~~~sql
CREATE STREAM foo
FROM SOCKET
OPTIONS(
  'port'='1337'
);
~~~