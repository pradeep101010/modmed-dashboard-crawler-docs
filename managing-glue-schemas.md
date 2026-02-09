# AWS Glue Crawler: Schema Detection and Table Creation

## Overview

This guide explains how AWS Glue crawlers detect schemas, group data into tables, and handle schema evolution. 

---

## Table of Contents

1. [How Crawlers Work](#how-crawlers-work)
2. [Stage 1: Format Recognition](#stage-1-format-recognition)
3. [Stage 2: Schema Similarity Analysis](#stage-2-schema-similarity-analysis)
4. [Configuration Options](#configuration-options)
5. [Managing Schema Evolution](#managing-schema-evolution)
6. [QuickSight Integration](#quicksight-integration)

---

## How Crawlers Work

When a crawler reads files from an Amazon S3 bucket, it executes the following steps in order:

1. **Format Recognition** – Classifiers parse files and construct schemas
2. **Schema Similarity Check** – Generated schemas are compared across files and folders
3. **Table Construction** – One or more tables are created based on similarity analysis

---

## Stage 1: Format Recognition

### Purpose

Identify the data format and create an initial schema for each file or folder.

### Process

**Input:** Raw data files in Amazon S3

**Output:** 
- Classification string (e.g., `json`, `csv`, `parquet`)
- Inferred schema with column names and data types

**Certainty Score:** A value between 0.0 and 1.0 indicating the classifier's confidence level

### Decision Logic
```
IF any classifier returns certainty = 1.0
    → Use that classifier's schema
ELSE IF multiple classifiers return certainty > 0.0
    → Use the classifier with the highest certainty
ELSE
    → Return "UNKNOWN"
```

### Example
```
File: sales_data.csv
Content: id,product,price
         1,Widget,10.00

Classifier Process:
├─ Custom CSV Classifier → certainty = 1.0 ✓
└─ Output: format = "csv"
           schema = {id: int, product: string, price: decimal}
```

---

## Stage 2: Schema Similarity Analysis

### Purpose

Determine whether multiple S3 objects should be grouped into a single table or split into separate tables.

### Inputs

- Schemas created by classifiers from multiple files and folders
- Data compatibility factors (format, compression, path structure)

### The 70% Threshold Rule

AWS Glue uses a 70% similarity threshold to determine whether schemas should be grouped together. This threshold applies in two contexts:

#### Case 1: Within a Single Folder (Similarity ≥ 70%)

**Scenario:**
```
Folder contains 10 files:
├─ 8 files with Schema A: {id, name, age}
└─ 2 files with Schema B: {id, name, age, city}
```

**Calculation:** 80% of files share Schema A

**Result:** Threshold exceeded (80% > 70%) → **1 table created** with merged schema `{id, name, age, city}`

---

#### Case 2: Within a Single Folder (Similarity < 70%)

**Scenario:**
```
Folder contains 10 files:
├─ 5 files with Schema A: {id, name, age}
└─ 5 files with Schema B: {order_id, product, price}
```

**Calculation:** 50% of files with Schema A, 50% with Schema B

**Result:** Threshold not met (50% < 70%) → **2 separate tables created**

---

#### Case 3: Across Folders (Similarity ≥ 70%)

**Scenario:**
```
Folder 1: Schema {id, name, age}
Folder 2: Schema {id, name, age, city}
```

**Calculation:** 3 out of 4 columns match = 75% similar

**Result:** Threshold exceeded (75% > 70%) → **1 table created** with partitions

---

#### Case 4: Across Folders (Similarity < 70%)

**Scenario:**
```
Folder 1: Schema {id, name, age}
Folder 2: Schema {id, first_name, last_name, age}
```

**Calculation:** 2 out of 5 unique columns match = 40% similar

**Result:** Threshold not met (40% < 70%) → **2 separate tables created**

---

### Default Behavior Summary

- **If schemas are >70% similar** → Create 1 table with merged schema
- **If schemas are ≤70% similar** → Create separate tables

### Potential Issues with Default Behavior

1. **Multiple tables from a single folder** – Files with different schemas in the same folder may be split into separate tables, complicating data management
2. **Schema rewrites** – If folder schemas diverge below 70% similarity over time, existing table definitions may be split or rewritten, potentially breaking downstream queries and dashboards

---

## Configuration Options

### Option 1: "Create a single schema for each S3 path"

This option modifies the default crawler behavior to ensure consistent table creation.

#### What It Does

- **Ignores schema similarity check** among files within a folder (bypasses the 70% threshold)
- **Creates ONE table per S3 path** regardless of schema differences within that path
- **Merges all schemas** via UNION operation
- **Works even with 0% similarity** between files in the same folder

#### Important Notes

- This option only removes the similarity check for files **within the same folder**
- When comparing schemas **across different folders**, the standard 70% similarity check still applies
- Even with this option enabled, **multiple tables will still be created** if data incompatibility is detected (e.g., different file formats or compression types)

#### Example

**Without this option:**
```
s3://bucket/sales/
├─ file1.csv: {A, B}
└─ file2.csv: {C, D}

Result: 2 tables (0% similarity)
```

**With "Create a single schema for each S3 path":**
```
s3://bucket/sales/
├─ file1.csv: {A, B}
└─ file2.csv: {C, D}

Result: 1 table with schema {A, B, C, D}
```

---

### Option 2: "Add new columns only"

This schema change policy controls how the crawler updates existing tables when schema differences are detected.

#### What It Does

When the crawler runs and compares the existing Glue table schema with newly discovered schemas:

**Actions Performed:**
- **Add new columns** that appear in the data but don't exist in the Glue table

**Actions NOT Performed:**
- **Remove columns** that exist in the Glue table but are missing from new data
- **Change column data types** (e.g., from `int` to `string`)
- **Rename columns**

#### Benefits

- Preserves backward compatibility with existing queries and dashboards
- Prevents accidental schema changes from temporary data issues
- Allows safe schema evolution over time

#### Example

**Existing Glue Table:**
```
Schema: {id, product, price}
```

**New CSV File:**
```
Schema: {id, product, price, region}
```

**Crawler Result with "Add new columns only":**
```
Updated Schema: {id, product, price, region}
Old data: region = NULL
New data: region populated
```

---

## Managing Schema Evolution

### Scenario

You have existing CSV files and want to add new columns over time without disrupting existing analytics.

### Recommended Configuration

Enable **both** of the following crawler settings for optimal schema evolution:

#### 1. "Create a single schema for each S3 path"
- Ensures all files in the S3 path become ONE table
- Merges schemas from all files

#### 2. "Add new columns only" (Schema Change Policy)
- Only adds new columns to existing table schema
- Does NOT remove columns that exist in catalog but are missing from source files
- Does NOT update column data types

### Configuration Steps

**Step 1: Configure Crawler Settings**

1. Navigate to **AWS Glue Console**
2. Select your crawler → Click **Edit**
3. Navigate to **"Set output and scheduling"**
4. Expand **"Advanced Options"**
5. ☑ Check **"Create a single schema for each S3 path"**
6. Under **"When the crawler detects schema changes in the data store, how should AWS Glue handle table updates in the data catalog?"**
   - Select **"Add new columns only"**
7. Click **Update**

**Step 2: Run the Crawler**

After configuration, run the crawler to apply the new settings. The crawler will:
- Detect new columns in your data
- Add them to the existing table schema
- Preserve all existing columns and their data types

---

## QuickSight Integration

### Important Note

**Amazon QuickSight datasets do NOT automatically detect schema changes** from AWS Glue or Amazon Athena tables.

### Why Manual Refresh is Required

QuickSight caches the dataset schema for performance optimization. When the underlying Athena or Glue table schema changes:
- QuickSight continues using the cached schema
- New columns remain invisible until the cache is refreshed
- You must manually trigger a refresh to detect changes

### Steps to Refresh QuickSight Dataset Schema

1. Navigate to **QuickSight Console**
2. Go to **"Datasets"**
3. Select your dataset
4. Click **"Edit dataset"**
5. Click **"Save & Publish"**
   - This forces QuickSight to re-query the Athena table schema
6. New columns now appear in the field list
7. You can now use the new columns in your dashboards

### Complete Workflow
```
1. Add new columns to source CSV files
   ↓
2. Run AWS Glue Crawler
   ├─ Crawler detects new columns
   └─ Updates Glue table schema (with "Add new columns only")
   ↓
3. Verify in Amazon Athena
   └─ Query new columns to confirm they exist
   ↓
4. Refresh QuickSight Dataset
   └─ Edit dataset → Save & Publish
   ↓
5. Update Dashboard
   └─ Add new fields to visualizations
   ↓
6. Publish Updated Dashboard
   └─ Users can now see and interact with new data
```

---

## Best Practices

### For Reliable Schema Management

1. **Use both configuration options together**
   - "Create a single schema for each S3 path"
   - "Add new columns only"

2. **Organize data thoughtfully**
   - Keep similar data in the same S3 path
   - Separate fundamentally different data types into different paths

3. **Document schema changes**
   - Track when columns are added
   - Communicate changes to dashboard users

4. **Test before production**
   - Verify new columns in Athena before refreshing QuickSight
   - Test updated dashboards before publishing

### When NOT to Use "Create a single schema for each S3 path"

Avoid this option when:
- Files in the same folder represent fundamentally different data types
- Schema differences would result in excessive NULL values
- Separate tables would provide better data organization

---

## Troubleshooting

### Issue: Crawler Creates Multiple Tables Unexpectedly

**Cause:** Schema similarity falls below 70% threshold

**Solution:** Enable "Create a single schema for each S3 path" option

---

### Issue: QuickSight Doesn't Show New Columns

**Cause:** Dataset schema cache not refreshed

**Solution:** Edit dataset → Save & Publish to force schema refresh

---

### Issue: Old Columns Disappearing from Table

**Cause:** Default schema change policy removes columns missing from new data

**Solution:** Change schema change policy to "Add new columns only"

---

### Issue: Too Many NULL Values in Query Results

**Cause:** Schemas too different, forced into single table

**Solution:** 
- Consider separating into multiple tables
- Restructure data for better schema consistency
- Evaluate if "Create single schema" is appropriate for your use case

---

## References

- [AWS Glue Crawler Documentation](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [Creating a single schema for each Amazon S3 include path](https://docs.aws.amazon.com/glue/latest/dg/crawler-grouping-policy.html)
- [Preventing a crawler from changing an existing schema](https://docs.aws.amazon.com/glue/latest/dg/crawler-schema-changes-prevent.html)
- [Amazon QuickSight Dataset Management](https://docs.aws.amazon.com/quicksight/latest/user/working-with-data-sets.html)

---