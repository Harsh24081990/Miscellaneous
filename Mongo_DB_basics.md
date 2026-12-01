# **MongoDB – Basic Knowledge for Beginners**

## **1. What is MongoDB?**

**MongoDB is a NoSQL, document-oriented database** used to store, retrieve, and manage data.

Unlike traditional relational databases such as Oracle, PostgreSQL, and SQL Server, MongoDB stores data as **documents (BSON, a binary format similar to JSON)** instead of rows and columns.

For example, consider employee information.

**In PostgreSQL / Oracle (SQL database):**

| emp_id | name  | department | salary |
| ------ | ----- | ---------- | ------ |
| 101    | Rahul | IT         | 80000  |
| 102    | Priya | HR         | 70000  |

**In MongoDB (NoSQL database):**

```
{
  "emp_id": 101,
  "name": "Rahul",
  "department": "IT",
  "salary": 80000
}
```

Each employee is stored as a separate document inside a collection.

## **2. SQL vs MongoDB terminology**

| SQL (Oracle / PostgreSQL) | MongoDB                         |
| ------------------------- | ------------------------------- |
| Database                  | Database                        |
| Table                     | Collection                      |
| Row                       | Document                        |
| Column                    | Field                           |
| Primary Key               | `_id`                           |
| JOIN                      | `$lookup` (join-like operation) |
| SQL query                 | MongoDB query                   |

**Important:** MongoDB supports a flexible schema, meaning documents in the same collection can have different fields.

For example, one employee document can contain 5 fields, while another contains 7 fields.

## **3. How MongoDB stores data**

**Database: companyDB**

employees

Employee 101

Employee 102

departments

IT

HR

Database → Collections → Documents

## **4. Basic MongoDB commands**

MongoDB supports CRUD operations: **Create, Read, Update, Delete**.

Assume we have an `employees` collection.

**Insert a document**

```
db.employees.insertOne({
  emp_id: 101,
  name: "Rahul",
  salary: 80000
})
```

**Read all documents**

```
db.employees.find()
```

**Read employees earning above 50000**

```
db.employees.find({
  salary: { $gt: 50000 }
})
```

**Update a document**

```
db.employees.updateOne(
  { emp_id: 101 },
  { $set: { salary: 90000 } }
)
```

**Delete a document**

```
db.employees.deleteOne({
  emp_id: 101
})
```

These commands can be executed in `mongosh` (MongoDB Shell).

## **5. SQL vs MongoDB query examples**

| Operation  | SQL                       | MongoDB                  |
| ---------- | ------------------------- | ------------------------ |
| Select all | `SELECT * FROM employees` | `db.employees.find()`    |
| Filter     | `WHERE salary > 50000`    | `{salary: {$gt: 50000}}` |
| Insert     | `INSERT INTO ...`         | `insertOne()`            |
| Update     | `UPDATE ...`              | `updateOne()`            |
| Delete     | `DELETE FROM ...`         | `deleteOne()`            |

MongoDB also supports indexes, aggregations, transactions, and validation.

## **6. Why do companies use MongoDB?**

MongoDB is commonly used when applications need flexible data structures and scalable storage.

**Typical use cases:**

- E-commerce applications: product catalogs with different attributes.
- Web/mobile applications: user profiles and preferences.
- IoT applications: storing sensor readings.
- Content management: articles, metadata, and comments.
- Applications where data structures change frequently.

## **7. MongoDB vs PostgreSQL vs Databricks**

Since you're working with Databricks and PostgreSQL, this comparison will help.

| Feature        | MongoDB           | PostgreSQL           | Databricks                        |
| -------------- | ----------------- | -------------------- | --------------------------------- |
| Type           | NoSQL database    | Relational database  | Data analytics platform           |
| Storage        | BSON documents    | Rows and columns     | Delta/Parquet and other formats   |
| Main purpose   | Application data  | Transactional data   | Big data processing and analytics |
| Query language | MongoDB Query API | SQL                  | SQL, Python, Scala                |
| Schema         | Flexible          | Typically structured | Structured and semi-structured    |

## **8. Can Databricks read data from MongoDB?**

**Yes.** Databricks can read MongoDB collections using the MongoDB Spark Connector.

Example PySpark syntax (MongoDB Spark Connector 10.x):

```
df = (    spark.read    .format("mongodb")    .option("spark.mongodb.read.connection.uri",            "<mongodb_connection_uri>")    .option("database", "companyDB")    .option("collection", "employees")    .load())display(df)
```

Save that data into a Databricks Delta table:

```
df.write \  .format("delta") \  .mode("append") \  .saveAsTable("employees_delta")
```

This assumes the connector is installed and MongoDB is reachable. In production, store credentials securely rather than hardcoding them.

## **9. Five important MongoDB concepts for interviews**

1. **Document:** A single record stored in BSON format.
2. **Collection:** A group of documents, similar to a SQL table.
3. **Replica Set:** Multiple MongoDB instances maintaining copies of data for high availability.
4. **Sharding:** Distributing data across multiple servers for horizontal scalability.
5. **Aggregation Pipeline:** Processing data using stages such as `$match`, `$group`, and `$project`, similar to SQL filtering, grouping, and selecting columns.

**Key takeaway:** MongoDB is mainly used for operational applications that benefit from flexible document storage, while Databricks is primarily used for large-scale data engineering, transformations, and analytics. They can work together in the same data pipeline.
