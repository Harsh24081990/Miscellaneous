# Data File Formats – Spark & Databricks Notes

## 1. Classification of Data Formats

| Category               | Common formats            | Description                                                   |
| ---------------------- | ------------------------- | ------------------------------------------------------------- |
| Structured             | CSV, TSV, Fixed-width TXT | Data organized into rows and columns                          |
| Semi-structured        | JSON, XML                 | Hierarchical or flexible schema                               |
| Columnar               | Parquet, ORC              | Optimized for analytical queries                              |
| Row-based binary       | Avro                      | Optimized for serialization and data exchange                 |
| Lakehouse table format | Delta Lake                | Adds ACID transactions and table management on top of Parquet |
| Unstructured           | PDF, Images, MP3, MP4     | No predefined tabular structure                               |
| Configuration          | YAML                      | Commonly used for CI/CD and configuration files               |

**Note:** These classifications overlap. For example, Parquet can store structured data, and Delta Lake is a table format rather than a standalone file encoding.

## 2. Important File Formats

### TXT (Text File)

- Plain-text file with no mandatory structure.
- Can contain fixed-width, delimited, or free-form data.
- Commonly used for logs and legacy-system extracts.

**Sample file: `employee.txt`**

```
101|Amit|IT|50000
102|Rahul|HR|45000
103|Priya|Finance|60000
```

Here, the pipe (`|`) is used as a delimiter.

### CSV (Comma-Separated Values)

- Text-based, row-oriented format representing tabular data.
- Values are separated by delimiters (comma, pipe, tab, etc.).
- Does not inherently store column data types or schema.
- Commonly used for source-system extracts and data exchange.

**Sample file: `employee.csv`**

```
emp_id,name,department,salary
101,Amit,IT,50000
102,Rahul,HR,45000
103,Priya,Finance,60000
```

CSV is easy to read but usually requires schema inference or explicit schema definition in Spark.

### JSON (JavaScript Object Notation)

- Semi-structured, text-based format.
- Uses key-value pairs `{}` and arrays `[]`.
- Supports nested objects and arrays.
- Commonly used for REST APIs, logs, and event data.
- Spark commonly reads newline-delimited JSON (one JSON object per line).

**Sample file: `employee.json`**

```
{
  "emp_id": 101,
  "name": "Amit",
  "department": "IT",
  "skills": ["Python", "Spark"],
  "address": {
    "city": "Pune",
    "state": "Maharashtra"
  }
}
```

**Example of newline-delimited JSON (JSON Lines):**

```
{"emp_id":101,"name":"Amit"}
{"emp_id":102,"name":"Rahul"}
```

This second example is the common default input structure for `spark.read.json()`.

### XML (Extensible Markup Language)

- Semi-structured, text-based format.
- Uses opening and closing tags to represent hierarchical data.
- Supports elements, attributes, and nested structures.
- **XSD (XML Schema Definition)** and **DTD (Document Type Definition)** can validate XML structure.
- Not every XML file requires an XSD or DTD.
- Common in legacy enterprise systems and system-to-system integrations.

**Sample file: `employee.xml`**

```
<employees>
    <employee>
        <emp_id>101</emp_id>
        <name>Amit</name>
        <department>IT</department>
    </employee>
    <employee>
        <emp_id>102</emp_id>
        <name>Rahul</name>
        <department>HR</department>
    </employee>
</employees>
```

Here, `<employees>` is the root element, and `<employee>` represents an individual employee record.

**Sample XSD file: `employee.xsd` (simplified)**

```
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="emp_id" type="xs:int"/>
    <xs:element name="name" type="xs:string"/>
</xs:schema>
```

This illustrates XSD data-type definitions. A complete XSD validating the sample XML would also define the `employees` root, repeating `employee` elements, and their child elements.

### AVRO (2009)

- Binary, row-oriented serialization format.
- Stores schema information with the data.
- Supports schema evolution.
- Commonly used with Kafka ecosystems, data streaming, and data exchange.
- Suitable when complete records are frequently read or written.

**Sample file: `employee.avro`**

Avro stores data in binary format, so it cannot be directly read as ordinary text.

**Logical representation of an Avro record:**

```
{
  "emp_id": 101,
  "name": "Amit",
  "department": "IT"
}
```

**Example Avro schema:**

```
{
  "type": "record",
  "name": "Employee",
  "fields": [
    {"name": "emp_id", "type": "int"},
    {"name": "name", "type": "string"},
    {"name": "department", "type": "string"}
  ]
}
```

The actual Avro container file stores binary-encoded records along with schema metadata.

### ORC (Optimized Row Columnar, 2013)

- Binary, columnar storage format.
- Supports compression, column pruning, and predicate pushdown.
- Strong integration with Hive and Hadoop ecosystems.
- Used for data warehousing and analytical workloads.

**Sample file: `employee.orc`**

ORC is a binary format. Its logical data may look like:

```
emp_id | name  | department
101    | Amit  | IT
102    | Rahul | HR
103    | Priya | Finance
```

Internally, ORC organizes values by column rather than storing complete rows together.

### PARQUET (2013)

- Binary, columnar storage format.
- Highly optimized for analytical processing in Spark and Databricks.
- Reads only required columns (**column pruning**) and can skip irrelevant data.
- Supports efficient compression and encoding techniques:
  - **RLE:** Run-Length Encoding
  - **Dictionary Encoding:** Replaces repeated values with dictionary references.
  - **Bit Packing:** Stores values using fewer bits.
- Commonly used in data lakes, ETL pipelines, and analytical workloads.

**Sample file: `employee.parquet`**

Parquet is binary, but conceptually the data looks like:

```
emp_id column  : 101, 102, 103
name column    : Amit, Rahul, Priya
department     : IT, HR, Finance
salary column  : 50000, 45000, 60000
```

This is a simplified illustration of column-oriented organization; actual Parquet files store encoded data in column chunks within row groups.

**Example:** If a Spark query selects only `name` and `salary`, Parquet can avoid reading the other columns.

### DELTA LAKE

- A lakehouse table format built on top of Parquet files.
- Uses a transaction log (`_delta_log`) to manage table changes.
- Supports:
  - **ACID transactions**
  - `UPDATE`, `DELETE`, and `MERGE`
  - Schema enforcement and schema evolution
  - Time Travel (querying previous table versions, subject to retention)
- Default table format in modern Databricks environments.
- Commonly used for Bronze, Silver, and Gold tables in Medallion Architecture.

**Sample Delta table storage structure:**

```
employees/
    part-00000-abc.snappy.parquet
    part-00001-def.snappy.parquet

    _delta_log/
        00000000000000000000.json
        00000000000000000001.json
```

The Parquet files store the actual data.

The `_delta_log` directory records transaction information and table changes. Delta tables may also contain checkpoint files.

**Example:**

```
UPDATE employees
SET salary = 65000
WHERE emp_id = 101;
```

Delta Lake supports this operation through transactional updates to table data and metadata.

### YAML (YAML Ain't Markup Language)

- Human-readable format commonly used for configuration.
- Supports key-value pairs, lists, and nested structures.
- Common in CI/CD, deployment configurations, and Databricks Asset Bundles.

**Sample file: `config.yaml`**

```
project:
  name: employee_pipeline
  environment: dev

source:
  format: csv
  path: /mnt/source/employees.csv

target:
  format: delta
  table: employees

settings:
  overwrite: true
  partitions: 4
```

This is an illustrative pipeline configuration, not a complete Databricks Asset Bundle definition.

## 3. Parquet vs ORC vs Avro

| Feature         | Parquet         | ORC            | Avro                       |
| --------------- | --------------- | -------------- | -------------------------- |
| Storage         | Columnar        | Columnar       | Row-based                  |
| Format          | Binary          | Binary         | Binary                     |
| Compression     | Excellent       | Excellent      | Supported                  |
| Best suited for | Spark analytics | Hive analytics | Streaming/data exchange    |
| Column pruning  | Yes             | Yes            | No native columnar pruning |
| Typical use     | Data lakes      | Hive/Hadoop    | Kafka/data exchange        |

**Parquet vs ORC:** Both are efficient columnar formats. Parquet is widely adopted in Spark/cloud analytics, while ORC has strong Hive integration. Actual query performance depends on workload, configuration, and engine.

## 4. Parquet vs Delta Lake

| Parquet                                                  | Delta Lake                                  |
| -------------------------------------------------------- | ------------------------------------------- |
| Data storage file format                                 | Table format built on Parquet               |
| Does not provide table-level ACID transactions by itself | Supports ACID transactions                  |
| No built-in transaction-log-based Time Travel            | Supports Time Travel                        |
| Often used for file exchange and analytics               | Preferred for managed data lakehouse tables |

## 5. Spark / Databricks Examples

```
# Read CSV
df = spark.read.option("header", "true").csv(path)

# Read JSON
df = spark.read.json(path)

# Read Parquet
df = spark.read.parquet(path)

# Read Delta
df = spark.read.format("delta").load(path)

# Save as Delta table
df.write.format("delta").mode("overwrite").saveAsTable("employees")
```

**Interview takeaway:** CSV and JSON are common ingestion formats, Avro is common for serialization and streaming, Parquet and ORC are optimized for analytics, and Delta Lake is widely used for reliable storage and processing in Databricks.



### **Key points to remember**

For most Databricks development projects, prioritize **CSV, JSON, Parquet, and Delta Lake**.

XML is important when working with legacy enterprise systems, whereas Avro and ORC are useful to understand for streaming, Hadoop, and data integration projects.

**Remember:** CSV, JSON, XML, and TXT are human-readable formats. Avro, ORC, and Parquet are binary formats. Delta Lake uses Parquet data files plus transactional metadata.
