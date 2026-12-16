---
title: "Blog 1 - Optimizing Amazon Athena Queries on S3"
date: 2026-11-22
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Optimizing Amazon Athena Queries on S3: Why Partitioning Alone Is Not Enough

{{% notice info %}}
**Published Facebook Post (AWS Study Group):** [View original post on Facebook](https://www.facebook.com/share/p/1HntBj9tEe/)
**Published Date:** November 22, 2026
{{% /notice %}}

A very common scenario when learning data storage and analytics on AWS goes like this: you push hundreds of thousands of log files or CSV/JSON datasets to **Amazon S3**, neatly organize folders by date (`year=/month=/day=`), and then run SQL queries using **Amazon Athena**.

In theory, **Partitioning** already narrows down the search scope. In practice, however, many queries still run slowly and incur higher **data scanned** costs than expected.

This post summarizes official AWS documentation to explain how Amazon Athena reads data from S3, why partitioning alone is not sufficient, and what architectural trade-offs you should evaluate when designing the storage layer. *(Note: This post focuses on architectural mechanisms from official AWS documentation and does not include custom production benchmark numbers.)*

---

### 1. Amazon Athena's Pricing and Data-Scanning Mechanism

**Amazon Athena** is a serverless interactive query service that lets you analyze data directly in Amazon S3 using standard SQL without provisioning servers or loading data into a traditional database.

The core rule to keep in mind is Athena's pricing model:

* Athena charges based on the **amount of data scanned** per query (with a minimum billed volume per query execution).
* Whenever you execute a `SELECT` statement, Athena has to fetch data from S3 to read and filter it. Therefore, the single most effective way to make Athena queries faster and cheaper is to **minimize the number of bytes Athena reads from S3**.

---

### 2. What Partitioning Solves - and Where Bottlenecks Remain

**Partitioning** organizes objects in S3 into folder hierarchies based on one or more key columns (for example, `s3://my-bucket/orders/year=2026/month=10/`). When a SQL query includes `WHERE year = '2026' AND month = '10'`, Athena skips all folders belonging to other months.

However, **inside the selected partition folder**, query speed and cost are still heavily impacted by two other factors:

#### (1) Row-based Formats vs. Columnar Storage Formats

* With row-based formats such as **CSV** or **JSON**, all column values for a single record are stored next to each other. Even if your table has **40 columns** and your query only requests `SELECT order_id, total_amount`, Athena must still scan the entire file from start to finish before extracting those 2 columns.
* By contrast, columnar formats such as **Apache Parquet** or **Apache ORC** store values of each column together in separate column chunks alongside file metadata. For the same `SELECT order_id, total_amount` query, Athena reads only the column blocks for `order_id` and `total_amount`, skipping the remaining 38 columns while also benefiting from superior compression ratios.

#### (2) The Small Files Problem

Suppose a daily partition folder holds **100 MB** of data in total, but instead of **1 file of 100 MB**, it is split into **50,000 tiny files** (~2 KB each).

During a query, Athena must spend significant time listing S3 objects, opening tens of thousands of HTTP connections, and reading headers/footers for every single file, while generating tens of thousands of S3 `GET` requests. At that point, the bottleneck is no longer SQL compute - it is **I/O and metadata overhead**.

![Comparison of Amazon Athena Query Optimization on S3: Row-based vs Columnar & Partitioning](/fcj-workshop-template/images/3-BlogsPosted/3.1-Blog1/athena-optimization.png)

---

### 3. Optimization Trade-offs: Why You Should Not Blindly Compact or Over-Partition

According to AWS performance tuning guidance, every optimization technique comes with trade-offs if applied mechanically:

* **Pre-processing / ETL & Compaction cost:** Application logs and IoT events are typically emitted as small JSON or CSV files. Converting them into **Parquet** and compacting them into larger files (AWS generally recommends target file sizes starting around **128 MB or larger**) requires an intermediate processing step (such as AWS Glue, AWS Lambda, or a batch compaction job), which introduces compute cost and pipeline latency before data is queryable.
* **Over-partitioning:** Partitioning by high-cardinality columns (such as `user_id` or per-minute timestamps) can create millions of partitions. In that case, the time Amazon Athena and the **AWS Glue Data Catalog** spend retrieving partition metadata (`GetPartitions`) can exceed the time spent reading the actual data files.

---

### 4. Design Checklist Before Structuring S3 Storage for Athena

1. Is the dataset purely for raw backup archival, or will it be queried frequently across specific column subsets?
2. Do the chosen **Partition Keys** appear consistently in `WHERE` clauses and have low-to-medium cardinality?
3. Is your ingestion pipeline writing thousands of tiny per-request files to S3, or does it buffer and compact batches cleanly?
4. Is the compute cost of running an ETL/compaction job into **Parquet/ORC** lower than the long-term savings from reduced Athena data scans?

---

### Conclusion

**Partitioning** tells Amazon Athena which folders it can safely skip, while **columnar storage formats (Parquet/ORC)** and **healthy file sizes** determine how fast and cheaply Athena reads inside the remaining folders. Understanding how these three levers work together prevents the common pitfall of having neat partition folders yet still facing slow queries and rising S3 scan bills.

### Official AWS References

* [Top 10 Performance Tuning Tips for Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)
* [Partitioning data in Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/partitions.html)
* [Using columnar storage formats (Parquet / ORC)](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html)
* [Amazon Athena Pricing (Data scanned model)](https://aws.amazon.com/athena/pricing/)

![Blog 1 on AWS Study Group](/fcj-workshop-template/images/3-BlogsPosted/3.1-Blog1/blog1-fb-post.png)

