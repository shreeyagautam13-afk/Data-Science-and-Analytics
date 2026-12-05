# Data-Science-and-Analytics
Assignments and practical work for Data Science and Analytics.
# Q1. Differentiate between KDD and Data Mining.

## Introduction

**KDD (Knowledge Discovery in Databases):** KDD is the complete process of discovering useful, valid, and meaningful knowledge from large datasets. It involves several stages, including data selection, preprocessing, transformation, data mining, and evaluation.

**Data Mining:** Data Mining is the process of extracting hidden patterns, relationships, and useful information from large datasets using statistical and machine learning techniques. It is an important step within the KDD process.

## Differences between KDD and Data Mining

| KDD (Knowledge Discovery in Databases) | Data Mining |
|:---|:---|
| 1. KDD is the complete process of discovering knowledge from data. | 1. Data Mining is the process of extracting patterns from data. |
| 2. It has a broader scope. | 2. It has a narrower scope than KDD. |
| 3. Its objective is to obtain useful and meaningful knowledge. | 3. Its objective is to identify hidden patterns and relationships. |
| 4. It consists of multiple stages, such as selection, preprocessing, transformation, mining, and evaluation. | 4. It mainly involves applying algorithms and techniques to discover patterns. |
| 5. It includes data cleaning and data preparation. | 5. It focuses on analyzing prepared data to extract patterns. |
| 6. It represents the overall knowledge discovery process. | 6. It uses techniques such as classification, clustering, regression, and association. |
| 7. Its output is evaluated and interpreted knowledge. | 7. Its output includes patterns, rules, relationships, and predictive models. |
| 8. KDD includes Data Mining as one of its important steps. | 8. Data Mining is a part of the KDD process. |

## Conclusion

KDD and Data Mining are closely related but differ in scope. KDD is the complete process of converting raw data into meaningful knowledge, whereas Data Mining is a major step within KDD that discovers hidden patterns and relationships from data.


---

# Q2. Differentiate between SQL and NoSQL.

## Introduction

**SQL (Structured Query Language):** SQL databases are relational database management systems (RDBMS) that store data in structured tables consisting of rows and columns. They use SQL to create, manage, manipulate, and retrieve data. They generally follow a predefined schema and maintain relationships between tables.

**NoSQL (Not Only SQL):** NoSQL databases are non-relational database systems designed to store and manage large volumes of structured, semi-structured, and unstructured data. They support flexible data models such as document-based, key-value, column-family, and graph databases.

## Differences between SQL and NoSQL

| SQL | NoSQL |
|:---|:---|
| 1. SQL databases follow the relational database model. | 1. NoSQL databases generally follow non-relational data models. |
| 2. Data is stored in tables consisting of rows and columns. | 2. Data is stored in documents, key-value pairs, columns, or graphs. |
| 3. They generally use a predefined or fixed schema. | 3. They generally support flexible or dynamic schemas. |
| 4. They use SQL as a standard query language. | 4. Query methods and languages vary depending on the database. |
| 5. They support relationships using primary keys and foreign keys. | 5. They often use embedded or referenced data instead of traditional table relationships. |
| 6. Traditionally, they are commonly scaled vertically by increasing server resources. | 6. Many are designed for horizontal scaling across multiple servers. |
| 7. They provide strong ACID transaction support. | 7. Transaction support varies by database; many also support ACID transactions. |
| 8. They are suitable for structured data and complex relational queries. | 8. They are suitable for flexible data structures and distributed applications. |

## Examples

- **SQL:** MySQL, PostgreSQL, Oracle Database, and Microsoft SQL Server.
- **NoSQL:** MongoDB, Redis, Apache Cassandra, and Neo4j.

## Conclusion

SQL and NoSQL databases are used for storing and managing data, but they differ in their data models, structure, and scalability approaches. SQL is suitable for structured data and relational operations, whereas NoSQL is useful for flexible data models and applications that require distributed scalability. The choice depends on the requirements of the application.
