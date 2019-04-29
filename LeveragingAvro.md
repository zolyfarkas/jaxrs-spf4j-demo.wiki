# Leveraging avro as a data format.

Avro is one of the many new serialization formats that have been created in the last 20 years. for a good introductions and also a comparison between with probably the 2 most popular alternatives [see](https://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html)

In this demo project we use avro for:

* wire format.
* log format.

## Why avro for wire format?

1. Multiple encodings support:
   * binary for efficiency.
   * json for ineroperability and debugging.
   * csv for interoperability and debugging.
2. Extensible. You can add you own metadata to the schema. (@beta, @displayName, ...)
3. Avro schemas have a Json representation.
4. Multiple language support.
5. Open source.

## Demo of a REST endpoint.

Start up the demo app as  described [at](https://github.com/zolyfarkas/jaxrs-spf4j-demo).

Let's try to get some data [from](http://127.0.0.1:8080/example/records?_Accept=application/json):

![images](images/json-response.png "json response")

As you can observe the writer schema info is provided by the content-schema HTTP header:

```
Content-Length: 505
content-schema: {"type":"array","items":{"$ref":"org.spf4j.demo:jaxrs-spf4j-demo-schema:0.3:2"}}
Content-Type: application/avro-x+json;charset=UTF-8
```

removing ?_Accept=application/json will yield the more efficient binary response:

```
Content-Length: 220
content-schema: {"type":"array","items":{"$ref":"org.spf4j.demo:jaxrs-spf4j-demo-schema:0.3:2"}}
Content-Type: application/avro
```

If we would desire the data in CSV format, since this endpoint is compliant we can use: ?_Accept=text/csv

```
Content-Length: 376
content-schema: {"type":"array","items":{"$ref":"org.spf4j.demo:jaxrs-spf4j-demo-schema:0.3:2"}}
Content-Type: text/csv;fmt=avro;charset=UTF-8
```

All the above is magically served by a endpoint definition like:

```
  @GET
  @Produces(value = {"application/avro", "application/avro-x+json", "application/octet-stream", "application/json", "text/csv"})
  List<DemoRecordInfo> getRecords();
```

This functionality is implemented by the [spf4j avro feature](https://github.com/zolyfarkas/spf4j-jaxrs/blob/master/spf4j-jaxrs-client/src/main/java/org/spf4j/jaxrs/common/providers/avro/AvroFeature.java) and leverages [Avro references](AvroReferences.md)

## Why avro for logs?

* structure. No need to write custom parsers. [See](https://zolyfarkas.github.io/core-schema/avrodoc.html#/schema/org%2Fspf4j%2Fbase%2Favro%2FLogRecord.avsc/org.spf4j.base.avro.LogRecord) for the record structure.
* efficiency. smaller in size due to binary format, and built in compression.

An example of how to use avro for logs (leverages [spf4j-logback](https://github.com/zolyfarkas/spf4j-logback) and [spf4j-jaxrs-actuator](https://github.com/zolyfarkas/spf4j-jaxrs)) is [at](https://github.com/zolyfarkas/jaxrs-spf4j-demo).

Show latest logs in text format:

![images](images/text-logs.png "text logs")

Show latest logs in JSON format:

![images](images/json-logs.png "json logs")

Browse cluster log files:

![images](images/log-files-cluster.png "log files cluester")

Show all Log files from a particular node:

![images](images/log-files-cluster-node.png "log files cluster node")

Download a log file:

![images](images/log-files-cluster-node-download.png "download log file")