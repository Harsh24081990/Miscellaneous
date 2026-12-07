## NOTES:
##### - Kafka data (payload) is generally in JSON format, but can be any other like csv, txt, avro etc. 
##### - Kafka stores messages as bytes (binary data), regardless of the original format. Then we convert it into readable format. 
##### - Kafka → readStream → Binary → String (JSON text) → JSON Parsing → Structured DataFrame → Delta Table.

----------------------------------------------
# KAFKA Guide
----------------------------------------------

# **Apache Kafka with Azure Databricks — Beginner to Interview Level**

**Apache Kafka is a distributed event-streaming platform used to collect, store, and deliver data continuously between applications and systems.**

In Azure Databricks projects, Kafka is commonly used to ingest real-time data, which Databricks processes using **Spark Structured Streaming** and stores in Delta Lake tables.

For example, if an e-commerce application generates thousands of orders every minute, Kafka can receive those order events and make them available to Databricks for near-real-time processing.

## **1. Kafka architecture — How it works**

**Source Applications (Producers)**

Websites, APIs, databases, payment systems

**Apache Kafka Cluster**

Topic: customer_orders

Partition 0

Offset 0

Offset 1

Offset 2

Partition 1

Offset 0

Offset 1

Offset 2

Partition 2

Offset 0

Offset 1

Offset 2

Kafka stores ordered records within each topic partition.

**Azure Databricks (Consumer)**

Spark Structured Streaming

**Delta Lake / Unity Catalog**

Bronze → Silver → Gold → Reporting

The following notes explain this architecture, its important terminology, and the code needed to implement it.

# Apache Kafka with Azure Databricks – Complete Beginner Notes

## 1. What is Apache Kafka?

Apache Kafka is an **open-source, distributed event-streaming platform** used to publish, store, and consume real-time data.

In simple terms, Kafka acts as an intermediary between systems generating data and systems processing that data.

**Example:**

An e-commerce application generates an order whenever a customer makes a purchase.

Instead of sending each order directly to Databricks, the application publishes an event to Kafka.

Databricks reads these events continuously and processes them.

**Common use cases:**

- Real-time payment transactions.
- Banking and fraud detection.
- Website clickstream analysis.
- Application logs and monitoring.
- IoT sensor data.
- Database Change Data Capture (CDC).
- Near-real-time ETL pipelines.

**Important:** Kafka is not a traditional relational database or file format. It is a distributed event-streaming platform that stores records durably for a configured retention period.

---

## 2. Important Kafka Terminology

### A. Producer

A **Producer is an application that sends messages to Kafka**.

Examples:

- Banking application sending transaction events.
- E-commerce website sending order events.
- CDC connector sending database changes.

Example message:

```
{
  "order_id": 101,
  "customer_id": 5001,
  "amount": 2500,
  "status": "PLACED"
}
```

The Producer sends this message to a Kafka Topic.

### B. Topic

A **Topic is a logical category where Kafka messages are stored**.

Examples:

```
customer_orders
payment_transactions
application_logs
employee_updates
```

Think of a Topic as a named stream of related records.

For example, all order events could be published to the `customer_orders` topic.

### C. Broker

A **Broker is a Kafka server that stores topic partitions and serves Producer/Consumer requests**.

A Kafka Cluster generally contains multiple Brokers for scalability and fault tolerance.

Example:

```
Kafka Cluster
    |
    |-- Broker 1
    |-- Broker 2
    |-- Broker 3
```

A Broker can run on a physical or virtual server.

### D. Kafka Partition

Each Kafka Topic is divided into one or more **Partitions**.

Example:

```
Topic: customer_orders
    |
    |-- Partition 0
    |-- Partition 1
    |-- Partition 2
```

Partitions allow Kafka to distribute data across Brokers and process messages in parallel.

**Important points:**

- Each partition contains an ordered sequence of messages.
- Ordering is guaranteed within a partition, not across the entire topic.
- Messages with the same key normally go to the same partition when a key-based partitioner is used, subject to configuration and partition-count changes.
- More partitions can support greater parallelism.

**Kafka Partition vs Spark Partition:**

| Kafka Partition                                      | Spark Partition                          |
| ---------------------------------------------------- | ---------------------------------------- |
| Stores a sequence of Kafka messages                  | Logical chunk of data processed by Spark |
| Belongs to a Kafka Topic                             | Belongs to a Spark DataFrame/RDD         |
| Managed by Kafka                                     | Managed by Spark                         |
| Used for message storage and consumption parallelism | Used for parallel data processing        |

They are different concepts.

### E. Offset

An **Offset is the position of a message within a Kafka partition**.

Example:

```
Partition 0:

Offset 0 → Order 101
Offset 1 → Order 102
Offset 2 → Order 103
Offset 3 → Order 104
```

Offsets help Consumers identify which messages to read.

**Important:**

- Offsets are unique within a partition, not globally across a topic.
- A Kafka message is uniquely identified by its Topic, Partition, and Offset.

### F. Consumer

A **Consumer is an application that reads messages from Kafka**.

Examples:

- Databricks Structured Streaming.
- Spark applications.
- Java/Python applications.
- Other downstream services.

In our project scenario:

**Databricks acts as a Kafka Consumer.**

### G. Consumer Group

A **Consumer Group is a group of Kafka Consumers working together to process messages from a topic**.

For ordinary Kafka consumer groups, partitions are assigned among Consumers so that each partition is actively consumed by one Consumer in that group at a time.

Example:

```
Topic: customer_orders
3 Partitions

Consumer Group A:
    Consumer 1 → Partition 0
    Consumer 2 → Partition 1
    Consumer 3 → Partition 2
```

Two different Consumer Groups can independently read the same messages.

**Databricks note:** Spark Structured Streaming's Kafka connector manages its own offset tracking using streaming checkpoints and does not rely on normal Kafka consumer-group offset commits for recovery.

### H. Replication Factor

Replication means Kafka stores copies of topic partitions on multiple Brokers for fault tolerance.

Example:

```
Partition 0
    |
    |-- Broker 1 → Leader
    |-- Broker 2 → Follower Replica
    |-- Broker 3 → Follower Replica
```

Replication Factor = 3 means three copies of the partition, including the leader.

If a Broker fails, Kafka can elect another eligible replica as leader, depending on configuration and replica availability.

### I. Retention Period

Kafka normally retains messages for a configured time or size limit, regardless of whether a Consumer has read them.

For example:

```
Retention Period = 7 days
```

Messages can generally be consumed again while they remain available.

Kafka does not automatically delete a message just because Databricks has processed it.

---

## 3. How Kafka Works – Step by Step

Consider an online shopping application.

**Step 1:** Customer places an order.

**Step 2:** The application (Producer) publishes an event to the `customer_orders` topic.

**Step 3:** Kafka stores the event in a Topic Partition with an Offset.

**Step 4:** Databricks reads Kafka messages using Spark Structured Streaming.

**Step 5:** Databricks converts the message data into DataFrame columns.

**Step 6:** Databricks applies transformations and writes to Delta Lake.

**Step 7:** Downstream Silver/Gold tables become available for analytics and reporting.

---

## 4. What is the Difference Between Kafka and Databricks?

| Apache Kafka                           | Azure Databricks                                    |
| -------------------------------------- | --------------------------------------------------- |
| Event-streaming platform               | Data engineering and analytics platform             |
| Receives and distributes events        | Processes and analyzes data                         |
| Stores messages for a retention period | Stores persistent analytical datasets in Delta Lake |
| Uses Topics and Partitions             | Uses DataFrames, Tables, Jobs                       |
| Producer/Consumer architecture         | Spark Structured Streaming processing               |

**Simple understanding:**

- Kafka delivers streaming events.
- Databricks processes streaming events.
- Delta Lake stores the processed data for long-term analytics.

---

## 5. How to Connect Kafka with Azure Databricks

Databricks uses **Spark Structured Streaming** to read Kafka messages.

Unlike Auto Loader, which uses `cloudFiles`, Kafka uses the format identifier `kafka`.

### Prerequisites

You need:

1. A Kafka Cluster or managed Kafka service.
2. Kafka Bootstrap Server address.
3. Kafka Topic name.
4. Network connectivity from Databricks to Kafka.
5. Kafka authentication credentials, if required.
6. Databricks compute supporting the Kafka connector.
7. A writable checkpoint location and appropriate Unity Catalog permissions.

### What is a Bootstrap Server?

A Bootstrap Server is the initial Kafka Broker address Databricks uses to connect to a Kafka Cluster.

Example:

```
kafka-broker1.example.com:9092
kafka-broker2.example.com:9092
```

It is a connection entry point, not necessarily the only Broker holding the messages.

Production connections normally provide multiple bootstrap servers.

---

## 6. PySpark Code – Read Kafka Messages

Assume:

```
Bootstrap Server: kafka-broker.example.com:9092
Topic: customer_orders
```

The following is a basic example for an accessible Kafka cluster. Production authentication settings may differ.

### Step 1: Read Kafka using readStream

```
df_kafka = (
    spark.readStream
    .format("kafka")
    .option(
        "kafka.bootstrap.servers",
        "kafka-broker.example.com:9092"
    )
    .option("subscribe", "customer_orders")
    .option("startingOffsets", "earliest")
    .load()
)
```

**Explanation:**

| Code                      | Meaning                          |
| ------------------------- | -------------------------------- |
| `spark.readStream`        | Creates a streaming DataFrame    |
| `.format("kafka")`        | Selects Kafka as the source      |
| `kafka.bootstrap.servers` | Kafka Cluster connection address |
| `subscribe`               | Kafka Topic to read              |
| `startingOffsets`         | Initial position for a new query |
| `.load()`                 | Defines the streaming source     |

**Important:** This creates a streaming DataFrame. It does not start processing until a streaming query is started.

### Step 2: Understand Kafka DataFrame Columns

Kafka provides metadata along with message contents.

| Column      | Meaning                           |
| ----------- | --------------------------------- |
| `key`       | Kafka message key (Binary)        |
| `value`     | Actual message payload (Binary)   |
| `topic`     | Topic name                        |
| `partition` | Kafka Partition number            |
| `offset`    | Message position in the partition |
| `timestamp` | Message timestamp                 |

Example message payload:

```
{"order_id":101,"customer_id":5001,"amount":2500}
```

**Important:** Kafka message values are returned as binary data by the Spark Kafka connector.

### Step 3: Convert Binary Data to String

```
from pyspark.sql.functions import col

df_string = df_kafka.select(
    col("value").cast("string").alias("message"),
    col("topic"),
    col("partition"),
    col("offset"),
    col("timestamp")
)
```

Now the JSON payload is available as a string column.

### Step 4: Convert JSON into DataFrame Columns

First, define a schema:

```
from pyspark.sql.types import (
    StructType,
    StructField,
    IntegerType,
    DoubleType
)

schema = StructType([
    StructField("order_id", IntegerType()),
    StructField("customer_id", IntegerType()),
    StructField("amount", DoubleType())
])
```

Parse the JSON:

```
from pyspark.sql.functions import from_json

df_parsed = (
    df_string
    .withColumn(
        "data",
        from_json(col("message"), schema)
    )
    .select(
        "data.*",
        "topic",
        "partition",
        "offset",
        "timestamp"
    )
)
```

The resulting DataFrame would conceptually look like:

| order_id | customer_id | amount | partition | offset |
| -------- | ----------- | ------ | --------- | ------ |
| 101      | 5001        | 2500   | 0         | 10     |
| 102      | 5002        | 3500   | 1         | 21     |
| 103      | 5003        | 4500   | 0         | 11     |

The partition and offset values shown are illustrative.

### Step 5: Write Data to a Delta Table

```
query = (
    df_parsed.writeStream
    .format("delta")
    .outputMode("append")
    .option(
        "checkpointLocation",
        "/Volumes/main/bronze/metadata/orders_checkpoint"
    )
    .trigger(processingTime="30 seconds")
    .toTable("main.bronze.customer_orders")
)
```

Here:

- `writeStream` starts the streaming output operation.
- `format("delta")` selects the Delta sink.
- `outputMode("append")` appends new output records.
- `checkpointLocation` tracks streaming progress.
- `processingTime="30 seconds"` configures a recurring micro-batch trigger.
- `toTable()` starts writing into the Unity Catalog Delta Table.

The target table must exist or be creatable, and the checkpoint location must be writable.

### Step 6: Read the Delta Table

```
df = spark.table("main.bronze.customer_orders")

display(df)
```

**Production note:** In a real project, it is usually better to preserve Kafka metadata and raw message payloads in the Bronze layer, then parse and validate them in Silver. This helps troubleshoot malformed records and support reprocessing.

---

## 7. What is Checkpointing?

Checkpointing is one of the most important concepts in Spark Structured Streaming.

A checkpoint stores metadata about a streaming query's progress, including Kafka offsets and committed micro-batches.

**Example:**

Suppose Kafka has 1,000 messages.

Databricks successfully processes the first 600 and then the job stops.

When the query restarts using the same checkpoint, Spark can resume from the recorded progress rather than restarting from the beginning.

### Checkpoint Example

```
.option(
    "checkpointLocation",
    "/Volumes/main/bronze/metadata/orders_checkpoint"
)
```

**Important points:**

- Checkpoints allow recovery after failures.
- Each independent streaming query should have its own checkpoint.
- Checkpoints should be stored in durable storage.
- Do not delete production checkpoints casually.
- `startingOffsets` is primarily used when a new query starts without an existing checkpoint.
- Checkpointing helps provide fault tolerance; end-to-end exactly-once results depend on the sink and pipeline design.

For Kafka-to-Delta streaming, Delta transactions and Structured Streaming checkpoints provide strong recovery guarantees when configured correctly.

---

## 8. What is startingOffsets?

The `startingOffsets` option controls where a new Spark streaming query begins reading Kafka messages.

| Value      | Meaning                                        |
| ---------- | ---------------------------------------------- |
| `earliest` | Read from the earliest offsets still available |
| `latest`   | Start from the latest available offsets        |

Example:

```
.option("startingOffsets", "earliest")
```

If a query already has a valid checkpoint, Spark normally resumes from checkpointed progress instead of applying `startingOffsets` again.

**Example scenario:**

Suppose Kafka already contains 1,000 messages.

- `earliest` → The initial query can read those retained messages.
- `latest` → The initial query starts at the end and processes newly arriving messages.

The actual behavior also depends on Kafka retention and whether offsets are still available.

---

## 9. What is Micro-Batch Processing?

Spark Structured Streaming commonly processes data in small batches rather than processing every event individually.

Example:

```
Kafka receives 1,000 messages.

Micro-Batch 1 → 300 messages
Micro-Batch 2 → 400 messages
Micro-Batch 3 → 300 messages
```

Each micro-batch processes a range of Kafka offsets.

**Example:**

```
.trigger(processingTime="30 seconds")
```

This configures Spark to attempt a new micro-batch approximately every 30 seconds, subject to processing time and resource availability.

It does not guarantee that every batch finishes within 30 seconds.

---

## 10. Kafka Authentication in Real Projects

Production Kafka clusters are usually secured.

Common authentication methods include:

- SASL/PLAIN over TLS.
- SASL/SCRAM over TLS.
- TLS/SSL certificates.
- OAuth-based authentication where supported.

### Example – SASL/PLAIN Authentication

```
username = dbutils.secrets.get(
    scope="kafka-secrets",
    key="username"
)

password = dbutils.secrets.get(
    scope="kafka-secrets",
    key="password"
)

jaas_config = (
    "kafkashaded.org.apache.kafka.common.security.plain."
    "PlainLoginModule required "
    f'username="{username}" password="{password}";'
)

df_kafka = (
    spark.readStream
    .format("kafka")
    .option(
        "kafka.bootstrap.servers",
        "kafka-broker.example.com:9093"
    )
    .option("subscribe", "customer_orders")
    .option("kafka.security.protocol", "SASL_SSL")
    .option("kafka.sasl.mechanism", "PLAIN")
    .option("kafka.sasl.jaas.config", jaas_config)
    .load()
)
```

This is an example for Kafka environments configured for SASL/PLAIN. Authentication must match the Kafka provider's requirements.

**Security best practices:**

- Store credentials in a Databricks Secret Scope or approved secret-management service.
- Never hardcode actual credentials.
- Never print the JAAS configuration or secrets.
- Grant only necessary Topic permissions.
- Verify networking, firewalls, and TLS settings.

**Remember:** Kafka authentication and ADLS authentication are different. Kafka credentials allow access to Kafka Topics, while ADLS identities/Unity Catalog permissions control access to cloud storage.

---

## 11. Kafka vs Auto Loader

This is particularly important for Databricks interviews.

| Kafka                                 | Auto Loader                                         |
| ------------------------------------- | --------------------------------------------------- |
| Event-streaming platform              | Databricks incremental file ingestion feature       |
| Reads messages/events from Topics     | Discovers and reads newly arriving files            |
| Spark format is `kafka`               | Spark format is `cloudFiles`                        |
| Common for application events and CDC | Common for CSV, JSON, Parquet files landing in ADLS |
| Uses Topic Partitions and Offsets     | Uses file discovery state and checkpoints           |

**Kafka example:**

```
df = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", server)
    .option("subscribe", "orders")
    .load()
)
```

**Auto Loader example:**

```
df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load("/Volumes/main/bronze/raw_files/")
)
```

**When to use which?**

- Applications produce continuous events → Kafka.
- Files are periodically uploaded to ADLS → Auto Loader.
- Database changes are published through CDC to Kafka → Kafka + Structured Streaming.

Kafka and Auto Loader are not competing technologies in every situation. They handle different source types, and both can feed Delta Lake.

---

## 12. Can Kafka Write Data to Databricks Directly?

Kafka itself does not directly write into a Databricks table in the basic architecture.

A processing or ingestion component is required.

For example:

```
Kafka Topic
     |
     v
Databricks Structured Streaming
     |
     v
Delta Lake Table
```

Other connectors and ingestion services may also move Kafka events to storage without requiring you to develop a custom PySpark notebook.

**Can Databricks write back to Kafka?**

Yes. Databricks supports Kafka as both a source and a sink.

Example:

```
output_df = df.selectExpr(
    "CAST(order_id AS STRING) AS key",
    "to_json(struct(*)) AS value"
)

query = (
    output_df.writeStream
    .format("kafka")
    .option(
        "kafka.bootstrap.servers",
        "kafka-broker.example.com:9092"
    )
    .option("topic", "processed_orders")
    .option(
        "checkpointLocation",
        "/Volumes/main/bronze/metadata/kafka_sink_checkpoint"
    )
    .start()
)
```

This is a simplified output example. It assumes `df` is a streaming DataFrame with an `order_id` column and that Kafka connectivity and permissions are configured.

Kafka sinks may write duplicate messages during retries, so downstream consumers should be designed to handle duplicates where necessary.

---

## 13. Important Production Considerations

| Area            | Best practice                                                       |
| --------------- | ------------------------------------------------------------------- |
| Authentication  | Secure credentials and encrypted connections                        |
| Checkpointing   | Use dedicated, durable checkpoints                                  |
| Schema          | Define explicit schemas or use controlled schema management         |
| Kafka retention | Ensure events remain available long enough for outages and recovery |
| Error handling  | Preserve malformed messages for troubleshooting                     |
| Scalability     | Monitor Kafka partition counts and Spark processing capacity        |
| Monitoring      | Track processing delays, failures, and Kafka consumer lag           |
| Data quality    | Validate and deduplicate events where necessary                     |
| Recovery        | Avoid resetting offsets/checkpoints without a recovery plan         |
| Delta storage   | Use Unity Catalog-governed tables                                   |

For very large or complex production pipelines, Lakeflow Declarative Pipelines can provide a higher-level way of developing and managing streaming ingestion pipelines.

---
# WRITE OUTPUT MODES
In Spark Structured Streaming, `df.writeStream.outputMode()`**&#x20;supports 3 modes:**

1. **Append**
2. **Update**
3. **Complete**

These modes determine **which rows are written to the output after each micro-batch**.

## **1. Comparison**

| Mode         | What it does                                                | Common use              |
| ------------ | ----------------------------------------------------------- | ----------------------- |
| **Append**   | Outputs only newly added result rows                        | Kafka → Delta ingestion |
| **Update**   | Outputs only rows updated since the previous trigger        | Streaming aggregations  |
| **Complete** | Outputs the entire updated result table after every trigger | Streaming aggregations  |

## **2. Example**

Suppose Kafka sends the following events:

**Micro-batch 1:**

| Department | Salary |
| ---------- | ------ |
| IT         | 1000   |
| HR         | 2000   |

**Micro-batch 2:**

| Department | Salary |
| ---------- | ------ |
| IT         | 3000   |

Assume we are performing:

```
df_result = df.groupBy("department").sum("salary")
```

Here is how the output modes differ:

AppendUpdateComplete

**Update Mode — output from micro-batch 2**

| Department | Updated total |
| ---------- | ------------- |
| IT         | 4000          |

Only IT is emitted because its aggregate changed. HR remains 2000 in Spark's aggregation state but is not emitted again.

## **3. Syntax**

```
df.writeStream \    .outputMode("append") \    .option("checkpointLocation", checkpoint_path) \    .toTable("main.bronze.orders")
```

You can replace `"append"` with `"update"` or `"complete"` when the streaming query and destination support that mode.

**Important for Databricks:** Delta Lake streaming sinks support **Append and Complete**, but not Update mode directly. For updating existing Delta table records, use `foreachBatch()` with `MERGE INTO` where appropriate.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **Interview takeaway**

- **Append:** Only new finalized rows.
- **Update:** Only new or modified result rows.
- **Complete:** Entire aggregation result after every trigger.

For a typical **Kafka → Databricks Bronze Delta table** pipeline, use **Append mode (default)**.

-------------------


## 14. Common Interview Questions

### Q1. What is Apache Kafka?

Kafka is a distributed event-streaming platform that allows applications to publish, store, and consume real-time events.

### Q2. What is a Kafka Topic?

A Topic is a logical category where related messages are published and stored.

### Q3. What is a Kafka Broker?

A Broker is a Kafka server that stores partition data and handles Producer/Consumer requests.

### Q4. What is a Kafka Partition?

A Kafka Partition is an ordered sequence of messages within a Topic, enabling parallelism and distributed storage.

### Q5. What is an Offset?

An Offset is the position of a message within a specific Kafka Partition.

### Q6. What is a Producer and Consumer?

A Producer publishes messages to Kafka. A Consumer reads messages from Kafka.

### Q7. How does Databricks consume Kafka data?

Using Spark Structured Streaming with `spark.readStream.format("kafka")`.

### Q8. Does Kafka data have to be JSON?

No. Kafka messages contain bytes. The payload can represent JSON, Avro, Protobuf, plain text, or other formats. Spark must deserialize the payload appropriately.

### Q9. What happens if the Databricks Streaming Job fails?

With a valid checkpoint and available Kafka offsets, Spark can resume from recorded processing progress.

### Q10. What is the difference between earliest and latest offsets?

`earliest` starts from the earliest retained messages, while `latest` starts from the latest offset position for a new query.

### Q11. What is a Consumer Group?

A Consumer Group is a logical group of consumers coordinating message processing. Different groups can independently consume the same Kafka Topic.

### Q12. Does Kafka delete messages after reading?

Normally no. Kafka retains records according to its configured retention or compaction policies.

### Q13. What is the difference between Kafka and Auto Loader?

Kafka transports and stores streaming events. Auto Loader incrementally discovers and reads files from cloud storage.

### Q14. How do you achieve fault tolerance in Kafka-to-Databricks streaming?

By using Kafka replication, suitable retention settings, Spark Structured Streaming checkpoints, and reliable/idempotent sink behavior.

### Q15. Can Databricks read historical Kafka messages?

Yes, if the messages are still retained in Kafka. You can start a new query from earlier available offsets.

---

## 15. Final Interview-Ready Answer

**Question: How do you use Kafka with Databricks in a real-time project?**

"In a real-time data engineering pipeline, Kafka acts as an event-streaming platform where source applications publish data to Kafka Topics.

Each Topic is divided into Partitions, and individual messages are identified using Offsets.

We use Spark Structured Streaming in Databricks with the Kafka source connector to consume these events incrementally.

Since Kafka messages are received as binary data, we deserialize them into the required format, such as JSON or Avro, and apply transformations using PySpark.

We then write the processed data into Delta Lake tables using `writeStream`, with checkpointing enabled for failure recovery.

For production, we also configure Kafka authentication, monitor streaming lag, manage schema changes, and implement data quality checks."

---

## 16. Quick Revision

| Concept            | Remember                                         |
| ------------------ | ------------------------------------------------ |
| Kafka              | Distributed event-streaming platform             |
| Producer           | Sends messages                                   |
| Consumer           | Reads messages                                   |
| Topic              | Logical category of messages                     |
| Broker             | Kafka server                                     |
| Partition          | Ordered sequence of messages                     |
| Offset             | Message position within a partition              |
| Consumer Group     | Coordinates consumers                            |
| Replication        | Copies partition data across Brokers             |
| `readStream`       | Creates a streaming DataFrame                    |
| `.format("kafka")` | Selects Kafka as the Spark data source           |
| `startingOffsets`  | Initial Kafka read position                      |
| `writeStream`      | Writes streaming output                          |
| Checkpoint         | Tracks streaming progress and supports recovery  |
| Delta Lake         | Persistent analytical storage for processed data |

**One-line summary:** Kafka receives and stores events, Spark Structured Streaming processes them, and Delta Lake stores the resulting data for analytics.



## **Recommended learning order**

Since you're already familiar with Spark transformations, DataFrames, ADLS, and Auto Loader, study Kafka in this order: **Producer/Consumer → Topic/Partition/Offset →&#x20;**`readStream`**&#x20;→ JSON parsing →&#x20;**`writeStream`**&#x20;→ Checkpointing**. These concepts will help you explain most basic Kafka-to-Databricks interview scenarios.

The examples follow the documented Kafka connector behavior in Azure Databricks. Kafka source messages arrive with binary `key` and `value` columns, and current Databricks guidance also supports managed Lakeflow pipelines for streaming ETL.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+3



Official references: [Azure Databricks – Connect to Apache Kafka](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/?utm_source=chatgpt.com) and [Apache Kafka Documentation](https://kafka.apache.org/documentation/?utm_source=chatgpt.com).
