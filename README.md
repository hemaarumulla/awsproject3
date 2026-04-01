# 🚀 AWS ETL Pipeline using S3 + Glue + Athena

## 📌 Project Overview

This project demonstrates a **serverless ETL pipeline on AWS** using a customer dataset from Kaggle.

The pipeline uses:

* **Amazon S3** → raw, transformed, and query result storage
* **AWS Glue** → crawler, catalog, and ETL transformation engine
* **Amazon Athena** → SQL querying on transformed data

This is a practical **Data Engineer / ETL Engineer portfolio project** that showcases data ingestion, cataloging, transformation, and analytics.

---

## 🏗️ Architecture

```text
Kaggle CSV Dataset
      ↓
S3 Source Bucket (raw/customer)
      ↓
Glue Crawler → Data Catalog Table
      ↓
Glue ETL Job → Transform / Clean
      ↓
S3 Target Bucket (processed)
      ↓
Athena → Query transformed data
      ↓
S3 Results Bucket (query outputs)
```

---

## 🛠️ AWS Services Used

* Amazon S3
* AWS Glue Crawler
* AWS Glue Data Catalog
* AWS Glue ETL Job
* Amazon Athena
* IAM Role

---

## 📂 Dataset

Dataset source: **Kaggle customer dataset**

Recommended columns:

* `customer_id`
* `first_name`
* `last_name`
* `email`
* `city`
* `country`
* `signup_date`
* `purchase_amount`
* `membership_type`

---

# ⚙️ Step-by-Step Implementation

## ✅ Step 1: Create S3 Buckets

Create 3 buckets:

```text
etl.source
etl.target
etl.results
```

### Folder structure in source bucket

```text
s3://etl.source/customer/
```

Upload Kaggle CSV file inside the `customer/` folder.

Example:

```text
s3://etl.source/customer/customers.csv
```

---

## ✅ Step 2: Create IAM Role for Glue

Create IAM role for Glue ↔ S3 communication.

### Required permissions

Attach:

* `AmazonS3FullAccess`
* `AWSGlueServiceRole`

Suggested role name:

```text
GlueS3ETLRole
```

---

## ✅ Step 3: Create Glue Crawler

Go to **AWS Glue → Crawlers → Create crawler**

### Source path

```text
s3://etl.source/customer/
```

### Configure

* Data source → S3
* IAM role → `GlueS3ETLRole`
* Output database → `customer_db`
* Table prefix → optional

Run crawler.

### ✅ Output

Crawler creates catalog table like:

```text
customer_table
```

inside Glue Data Catalog.

---

## ✅ Step 4: Verify in Athena

Open Athena and set query result location:

```text
s3://etl.results/
```

Select database:

```sql
customer_db
```

Run sample query:

```sql
SELECT * FROM customer_table LIMIT 10;
```

This verifies that Glue successfully cataloged the raw Kaggle CSV.

---

## ✅ Step 5: Create Glue ETL Job

Go to **Glue → ETL Jobs → Create Job**

Use:

* Visual ETL or script editor
* Source → Glue catalog table
* Target → S3

### Source

```text
customer_db.customer_table
```

### Target

```text
s3://etl.target/customer_cleaned/
```

### Common transformations

Apply transformations such as:

* remove null records
* standardize column names
* convert dates
* remove duplicates
* trim spaces
* filter invalid emails
* derive customer segment

Example output format:

* CSV
* Parquet ✅ recommended

Run the ETL job.

---

## ✅ Step 6: Observe Target Bucket

After successful ETL job:

```text
s3://etl.target/customer_cleaned/
```

contains transformed output files.

Example:

```text
part-0000.parquet
```

---

## ✅ Step 7: Query Transformed Data with Athena

Create another crawler for transformed target bucket:

```text
s3://etl.target/customer_cleaned/
```

Run crawler → create processed table.

Then query in Athena:

```sql
SELECT country, COUNT(*)
FROM cleaned_customer_table
GROUP BY country
ORDER BY COUNT(*) DESC;
```

---

# 🧯 Troubleshooting Guide

## ❌ 1) Crawler not detecting schema

### Causes

* wrong CSV delimiter
* header missing
* inconsistent rows
* empty files

### Fix

* verify CSV format from Kaggle
* ensure first row has headers
* remove malformed rows
* upload UTF-8 CSV

---

## ❌ 2) Glue Access Denied on S3

### Cause

IAM role missing S3 permissions.

### Fix

Attach:

```text
AmazonS3FullAccess
AWSGlueServiceRole
```

Also ensure bucket names in source/target are correct.

---

## ❌ 3) Athena query failed

### Causes

* result bucket not configured
* wrong database selected
* crawler not run

### Fix

Set Athena query result path:

```text
s3://etl.results/
```

Then refresh database and table metadata.

---

## ❌ 4) ETL Job failed

### Common reasons

* schema mismatch
* wrong column mapping
* null date parsing
* insufficient IAM role

### Fix

* validate schema in Glue catalog
* use `ApplyMapping`
* cast data types carefully
* test on 100 rows first

---

## ❌ 5) Output not visible in target bucket

### Cause

ETL target path wrong.

### Fix

Verify target:

```text
s3://etl.target/customer_cleaned/
```

and rerun the job.

---

# 🏁 Conclusion

This project is a **real-world AWS serverless ETL pipeline** built using a Kaggle customer dataset.

It demonstrates the complete ETL lifecycle:

> **Extract → Catalog → Transform → Load → Query**

This is highly valuable for **Data Engineering, ETL, and Cloud Analytics interviews**.
