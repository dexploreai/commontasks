# AWS Data Ingestion Common Docker Image — Functionality Checklist

This document captures a reusable approach for building a **common data ingestion Docker image** for AWS environments. The image can be used by **ECS Fargate**, **Lambda container images**, scheduled jobs, and in some cases as a helper/runtime layer around **AWS Glue** workflows.

The goal is to avoid rewriting the same ingestion logic again and again.

A strong common ingestion image should provide:

- AWS helper utilities
- S3 file operations
- File format readers and converters
- Schema validation
- Data quality checks
- SQS/SNS utilities
- Athena query helpers
- Glue Catalog helpers
- DynamoDB job status tracking
- Idempotency and retry utilities
- Backfill and replay support
- Structured logging, metrics, audit reports, and alerting

---

## 1. Overall idea

Think of the Docker image as:

```text
common-data-ingestion-image
  = AWS helpers
  + file readers/writers
  + validation utilities
  + format converters
  + queue/message utilities
  + Athena/Glue helpers
  + retry/idempotency/status tracking
  + observability
  + backfill/replay tools
```

The image should expose both:

1. A reusable code package.
2. A command-line interface.

Example usage:

```bash
python -m ingestion_common validate-file --config s3://config-bucket/orders.yaml

python -m ingestion_common convert \
  --input s3://raw/file.xlsx \
  --output s3://curated/file.csv

python -m ingestion_common run-athena --query-name row_count_check

python -m ingestion_common backfill \
  --dataset orders \
  --start-date 2026-05-01 \
  --end-date 2026-05-15
```

---

## 2. Suggested project structure

```text
ingestion-common/
  aws/
    s3_utils.py
    sqs_utils.py
    sns_utils.py
    athena_utils.py
    glue_catalog_utils.py
    dynamodb_status_store.py
    secrets_utils.py
    kms_utils.py

  files/
    csv_utils.py
    excel_utils.py
    json_utils.py
    parquet_utils.py
    xml_utils.py
    compression_utils.py
    encoding_utils.py

  validation/
    file_validation.py
    schema_validation.py
    data_quality.py
    duplicate_check.py
    pii_detection.py

  processing/
    converter.py
    splitter.py
    merger.py
    partitioner.py
    compactor.py
    deduplicator.py

  orchestration/
    job_runner.py
    retry_handler.py
    checkpoint_manager.py
    idempotency_manager.py
    backfill_runner.py

  observability/
    logger.py
    metrics.py
    audit.py
    alerting.py

  config/
    config_loader.py
    environment_loader.py

  cli/
    main.py
```

---

# 3. S3 common functionalities

S3 is the most common source and target for AWS ingestion jobs.

## 3.1 Basic S3 operations

Common functions:

```text
- Check if bucket exists
- Check if object exists
- Get object metadata
- Get object size
- Get object ETag
- Get object version ID
- Read object as bytes
- Read object as text
- Stream large object
- Upload file
- Upload bytes/string
- Multipart upload for large files
- Copy object
- Move object: copy + delete
- Delete object
- List objects by prefix
- List objects by date partition
- Paginated listing
- Generate presigned URL
- Add object tags
- Read object tags
- Update metadata
```

## 3.2 S3 path helpers

```text
- Parse s3://bucket/key
- Join S3 paths safely
- Extract filename
- Extract extension
- Extract partition values from path
- Build raw/staging/curated/quarantine/archive paths
- Normalize duplicate slashes
- Validate allowed prefix
```

Example input:

```text
s3://raw-bucket/orders/2026/05/15/file.csv
```

Expected parsed output:

```json
{
  "bucket": "raw-bucket",
  "key": "orders/2026/05/15/file.csv",
  "dataset": "orders",
  "date": "2026-05-15",
  "extension": "csv"
}
```

## 3.3 S3 ingestion folder functions

```text
- Move file to staging
- Move file to curated
- Move bad file to quarantine
- Move processed raw file to archive
- Write _SUCCESS marker
- Write _FAILED marker
- Write manifest.json
- Write quality_report.json
- Cleanup staging path
```

Recommended folder structure:

```text
raw/
staging/
curated/
quarantine/
archive/
audit/
manifests/
```

---

# 4. File format utilities

The Docker image should support common ingestion file formats.

---

## 4.1 CSV utilities

```text
- Read CSV with delimiter detection
- Read CSV with custom delimiter
- Read CSV with header
- Read CSV without header
- Detect encoding
- Detect newline style
- Validate header
- Normalize column names
- Trim spaces
- Remove empty rows
- Handle quoted values
- Handle escape characters
- Handle multiline fields
- Convert CSV to Parquet
- Convert CSV to JSON
- Split large CSV into chunks
- Merge small CSV files
- Count rows efficiently
- Sample first N rows
```

Common delimiters:

```text
comma      ,
pipe       |
tab        \t
semicolon  ;
caret      ^
```

---

## 4.2 Excel utilities

Excel is very common in real ingestion jobs and often needs special handling.

```text
- Read .xlsx
- Read .xls if needed
- List sheet names
- Read selected sheet
- Read all sheets
- Convert sheet to CSV
- Convert sheet to Parquet
- Validate required sheet exists
- Detect empty sheet
- Detect hidden sheet
- Handle merged cells
- Handle formula cells
- Convert formula value instead of formula text
- Normalize Excel date columns
- Handle blank rows before header
- Detect header row automatically
- Remove summary/footer rows
- Validate expected columns
- Split each sheet into separate output
```

Example command:

```bash
convert-excel \
  --input s3://raw/vendor/file.xlsx \
  --sheet Orders \
  --output s3://staging/orders/file.csv
```

Recommended compute:

```text
Small Excel file:
  Lambda or ECS Fargate

Large Excel file:
  ECS Fargate

Many Excel files:
  SQS + ECS Fargate workers

Excel to analytics table:
  Convert Excel to CSV/Parquet first, then use Glue/Athena if needed
```

---

## 4.3 JSON utilities

```text
- Validate JSON
- Validate NDJSON
- Flatten nested JSON
- Convert JSON to CSV
- Convert JSON to Parquet
- Extract specific JSON path
- Validate required fields
- Handle arrays
- Handle deeply nested objects
- Pretty-print JSON
- Compress JSON
```

---

## 4.4 Parquet utilities

```text
- Read Parquet schema
- Write Parquet
- Convert CSV to Parquet
- Convert JSON to Parquet
- Merge small Parquet files
- Validate Parquet file is readable
- Count rows
- Inspect columns
- Validate schema compatibility
- Add partition columns
- Compress using snappy/gzip/zstd
```

---

## 4.5 XML utilities

```text
- Validate XML
- Parse XML
- Flatten XML to rows
- Extract nodes by XPath
- Convert XML to JSON
- Convert XML to CSV
- Handle namespaces
```

---

## 4.6 Compression utilities

```text
- gzip decompress
- gzip compress
- zip extract
- zip multiple files
- tar/tar.gz support
- detect compression type
- validate compressed file is not corrupted
- reject zip bombs / unexpectedly huge decompression
```

---

# 5. Schema validation functions

Schema validation is a must-have for ingestion.

Common functions:

```text
- Load schema from local file
- Load schema from S3
- Load schema from Glue Catalog
- Validate required columns
- Validate unexpected columns
- Validate column order if strict
- Validate column data types
- Validate nullable columns
- Validate max length
- Validate date format
- Validate timestamp format
- Validate decimal precision
- Validate enum values
- Validate regex pattern
- Validate primary key present
- Validate composite key present
```

Example schema config:

```yaml
dataset: orders
version: 1
columns:
  - name: order_id
    type: string
    required: true

  - name: customer_id
    type: string
    required: true

  - name: order_date
    type: date
    format: yyyy-MM-dd
    required: true

  - name: amount
    type: decimal
    required: true
```

Common function:

```python
validate_schema(input_file, schema_config)
```

Example output:

```json
{
  "status": "FAILED",
  "missing_columns": ["order_id"],
  "unexpected_columns": ["extra_col"],
  "type_errors": [
    {
      "column": "amount",
      "row": 25,
      "value": "abc",
      "expected": "decimal"
    }
  ]
}
```

---

# 6. Data quality functions

Data quality checks should be reusable and config-driven.

Common checks:

```text
- Row count check
- Empty file check
- Duplicate row check
- Duplicate primary key check
- Null check
- Unique value check
- Min/max range check
- Date range check
- Future date check
- Referential validation
- Regex validation
- Enum validation
- Numeric range validation
- String length validation
- Freshness check
- Volume anomaly check
- File size anomaly check
- Column-level completeness percentage
- Record-level validity percentage
```

Example scenario:

```text
File has 100,000 rows.
Required column customer_id has 0.5% nulls.
Allowed threshold is 0%.
Move file to quarantine.
```

Example quality report:

```json
{
  "dataset": "orders",
  "input": "s3://raw/orders/file.csv",
  "total_records": 100000,
  "valid_records": 99800,
  "invalid_records": 200,
  "rules_passed": 8,
  "rules_failed": 2,
  "status": "FAILED"
}
```

---

# 7. Data transformation utilities

Common transformations:

```text
- Rename columns
- Drop columns
- Reorder columns
- Add static column
- Add ingestion timestamp
- Add source file name
- Add source system
- Add partition columns
- Cast data types
- Trim strings
- Lowercase/uppercase values
- Normalize booleans
- Normalize dates
- Normalize timestamps
- Standardize phone numbers
- Standardize country codes
- Replace null-like values
- Remove duplicate rows
- Mask sensitive fields
- Hash sensitive fields
```

Null-like values to normalize:

```text
NULL
null
None
N/A
NA
-
""
blank spaces
```

Boolean normalization:

```text
Y/N
Yes/No
true/false
1/0
T/F
```

Date normalization examples:

```text
05/15/2026
2026-05-15
15-May-2026
20260515
```

---

# 8. Partitioning utilities

Important for Athena and data lake ingestion.

Common functions:

```text
- Add dt partition
- Add year/month/day partitions
- Add region partition
- Add source_system partition
- Build partitioned S3 path
- Extract partition from input path
- Validate partition path
- Repair missing partitions
- Generate Athena ALTER TABLE ADD PARTITION
```

Example partition paths:

```text
s3://curated/orders/dt=2026-05-15/
s3://curated/orders/year=2026/month=05/day=15/
s3://curated/orders/source=vendorA/dt=2026-05-15/
```

Example utility:

```python
build_partition_path(
    base_path="s3://curated/orders",
    partitions={
        "source": "vendorA",
        "dt": "2026-05-15"
    }
)
```

Output:

```text
s3://curated/orders/source=vendorA/dt=2026-05-15/
```

---

# 9. SQS common functionalities

SQS is commonly used as the ingestion buffer and retry boundary.

Common functions:

```text
- Send message
- Send batch messages
- Receive messages
- Delete message
- Change visibility timeout
- Parse S3 event from SQS
- Parse custom ingestion message
- Handle partial batch failure
- Send failed message to DLQ
- Redrive DLQ messages
- Count approximate queue depth
- Read message attributes
- Add trace ID / job ID
```

Common message format:

```json
{
  "jobId": "job-123",
  "dataset": "orders",
  "source": "vendorA",
  "inputPath": "s3://raw/orders/file.csv",
  "outputPath": "s3://curated/orders/dt=2026-05-15/",
  "mode": "INCREMENTAL"
}
```

Useful functions:

```python
parse_s3_event_message(message)
send_ingestion_message(queue_url, payload)
delete_message_after_success(message)
extend_visibility_timeout(message, seconds)
```

---

# 10. SNS notification functions

SNS is useful for notifications and downstream fanout.

Common functions:

```text
- Publish success notification
- Publish failure notification
- Publish warning notification
- Publish data quality report
- Publish downstream event
- Publish with message attributes
- Publish to FIFO topic if needed
```

Example notification:

```json
{
  "status": "FAILED",
  "dataset": "orders",
  "jobId": "job-123",
  "input": "s3://raw/orders/file.csv",
  "reason": "Missing required column order_id"
}
```

Common SNS topics:

```text
ingestion-success-topic
ingestion-failure-topic
ingestion-warning-topic
downstream-processing-topic
```

---

# 11. Athena common functionalities

Athena is useful for validation, reconciliation, table operations, and downstream analytics.

Common functions:

```text
- Start Athena query
- Poll query status
- Wait until query completes
- Stop query
- Read query results
- Read query output from S3
- Run row count query
- Run duplicate check query
- Run null check query
- Run partition validation query
- Run CTAS query
- Run INSERT INTO query
- Run MSCK REPAIR TABLE
- Run ALTER TABLE ADD PARTITION
- Run DROP PARTITION
- Run data reconciliation query
```

Common helper:

```python
run_athena_query(
    query="select count(*) from orders where dt='2026-05-15'",
    database="curated",
    workgroup="ingestion",
    output_location="s3://athena-results/"
)
```

Useful predefined query types:

```text
- count_rows
- count_distinct_primary_key
- find_duplicates
- find_null_required_fields
- check_partition_exists
- compare_raw_vs_curated_count
```

---

# 12. Glue Catalog utilities

Even when processing runs in ECS Fargate, ingestion jobs often need to update the Glue Data Catalog.

Common functions:

```text
- Check if database exists
- Create database
- Check if table exists
- Create table
- Update table schema
- Get table schema
- Add partition
- Batch add partitions
- Delete partition
- List partitions
- Compare file schema with Glue schema
- Start crawler
- Check crawler status
- Start Glue job
- Check Glue job status
```

Common usage:

```text
After writing:
s3://curated/orders/dt=2026-05-15/

Add partition:
dt='2026-05-15'
```

---

# 13. DynamoDB status tracking utilities

A shared status tracker is one of the highest-value parts of the image.

Common functions:

```text
- Create job record
- Update job status
- Get job status
- Mark file as received
- Mark file as processing
- Mark file as succeeded
- Mark file as failed
- Mark file as quarantined
- Increment retry count
- Store error details
- Store row counts
- Store output path
- Conditional update for idempotency
- Check if file already processed
```

Suggested status values:

```text
RECEIVED
VALIDATING
VALIDATED
PROCESSING
WRITING
CATALOG_UPDATE
ATHENA_VALIDATION
SUCCEEDED
FAILED
QUARANTINED
SKIPPED_DUPLICATE
```

Recommended status table fields:

```text
jobId
dataset
source
inputPath
inputETag
inputVersionId
status
attemptCount
recordCount
validRecordCount
invalidRecordCount
errorCode
errorMessage
startedAt
completedAt
outputPath
```

---

# 14. Idempotency utilities

Idempotency is critical because S3, SQS, Lambda, and retry systems can process the same event more than once.

Common functions:

```text
- Generate idempotency key
- Check if file was already processed
- Lock processing for file
- Prevent two workers from processing same file
- Detect duplicate S3 event
- Detect duplicate SQS message
- Safely retry failed job
- Skip already successful job
- Reprocess only if force=true
```

Possible idempotency key:

```text
dataset + bucket + key + versionId
```

or:

```text
dataset + bucket + key + etag
```

Common function:

```python
acquire_processing_lock(idempotency_key)
```

If lock exists:

```text
Skip processing or return already-processing status.
```

---

# 15. Retry utilities

Common retry logic:

```text
- Retry with exponential backoff
- Retry only retryable errors
- Do not retry validation failures
- Retry AWS throttling errors
- Retry network timeouts
- Max attempt count
- Jitter
- Dead-letter after max attempts
```

Retryable examples:

```text
- S3 503 SlowDown
- ThrottlingException
- TooManyRequestsException
- Network timeout
- Athena temporary failure
```

Non-retryable examples:

```text
- Missing required column
- Invalid file format
- Access denied due to wrong IAM
- Malformed JSON
```

---

# 16. Backfill and replay utilities

Backfill/replay support is needed in almost every real ingestion system.

Common functions:

```text
- Reprocess one file
- Reprocess one date
- Reprocess date range
- Reprocess failed files
- Reprocess quarantine files
- Reprocess from manifest
- Generate manifest from S3 prefix
- Generate manifest from Athena query
- Generate manifest from DynamoDB failed records
- Force reprocess flag
- Dry run mode
```

Example command:

```bash
python -m ingestion_common backfill \
  --dataset orders \
  --start-date 2026-05-01 \
  --end-date 2026-05-15 \
  --mode failed-only
```

---

# 17. Manifest utilities

Manifests are very useful for batch processing and backfills.

Common functions:

```text
- Generate manifest
- Read manifest
- Validate manifest
- Split manifest into chunks
- Track manifest progress
- Mark each file success/failure
- Resume from last checkpoint
```

Example manifest:

```json
{
  "dataset": "orders",
  "mode": "BACKFILL",
  "files": [
    {
      "input": "s3://raw/orders/2026/05/01/file1.csv",
      "status": "PENDING"
    },
    {
      "input": "s3://raw/orders/2026/05/02/file2.csv",
      "status": "PENDING"
    }
  ]
}
```

---

# 18. Checkpoint utilities

Needed for long-running jobs and resumable backfills.

Common functions:

```text
- Save checkpoint
- Load checkpoint
- Resume from checkpoint
- Track last processed file
- Track last processed row/chunk
- Track last successful partition
- Store checkpoint in S3 or DynamoDB
```

Example checkpoint:

```json
{
  "jobId": "job-123",
  "lastProcessedFile": "s3://raw/orders/file100.csv",
  "lastProcessedRow": 500000,
  "status": "IN_PROGRESS"
}
```

---

# 19. Logging utilities

Use structured logs from day one.

Common functions:

```text
- Structured JSON logs
- Add jobId to every log
- Add dataset to every log
- Add inputPath to every log
- Add traceId/requestId
- Log start/end of each stage
- Log row count
- Log validation failures
- Log AWS request IDs where useful
- Mask sensitive values
```

Example log:

```json
{
  "level": "INFO",
  "jobId": "job-123",
  "dataset": "orders",
  "stage": "SCHEMA_VALIDATION",
  "input": "s3://raw/orders/file.csv",
  "message": "Schema validation completed",
  "durationMs": 1240
}
```

---

# 20. Metrics utilities

CloudWatch custom metrics to emit:

```text
- FilesReceived
- FilesProcessed
- FilesFailed
- FilesQuarantined
- RecordsRead
- RecordsWritten
- RecordsRejected
- BytesRead
- BytesWritten
- ProcessingDurationMs
- ValidationDurationMs
- AthenaQueryDurationMs
- DuplicateFilesSkipped
- RetryCount
```

Recommended dimensions:

```text
Dataset
SourceSystem
Environment
JobType
Status
```

Example:

```python
emit_metric(
    name="RecordsWritten",
    value=100000,
    dimensions={
        "Dataset": "orders",
        "Environment": "prod"
    }
)
```

---

# 21. Alerting utilities

Common alerting functions:

```text
- Send SNS alert
- Send Slack/webhook alert if allowed
- Send email alert
- Alert on validation failure
- Alert on repeated job failure
- Alert on missing expected file
- Alert on low row count
- Alert on high rejection rate
- Alert on Athena query failure
```

Example alert payload:

```json
{
  "severity": "HIGH",
  "dataset": "orders",
  "jobId": "job-123",
  "error": "Duplicate primary key count exceeded threshold",
  "input": "s3://raw/orders/file.csv"
}
```

---

# 22. Config loading utilities

Every ingestion job should be config-driven.

Supported config sources:

```text
- Local config file
- S3 config file
- Environment variables
- Secrets Manager
- Parameter Store
- Runtime overrides
```

Example config:

```yaml
dataset: orders
source: vendorA

input:
  path: s3://raw/orders/
  format: csv
  delimiter: ","

output:
  path: s3://curated/orders/
  format: parquet
  partitionBy:
    - dt

schema:
  path: s3://configs/schemas/orders_v1.yaml

quality:
  maxRejectedPercent: 1
  requiredColumns:
    - order_id
    - customer_id
    - order_date

notifications:
  successTopicArn: arn:aws:sns:...
  failureTopicArn: arn:aws:sns:...
```

---

# 23. Secrets and credentials utilities

Common functions:

```text
- Read secret from Secrets Manager
- Read parameter from SSM Parameter Store
- Cache secret locally during job
- Rotate-safe secret loading
- Validate required secret exists
- Never log secret values
```

Common uses:

```text
- DB password
- API token
- SFTP credential
- Vendor API key
```

---

# 24. External source ingestion utilities

If your ingestion jobs pull from outside AWS, include these helpers.

Common functions:

```text
- HTTP GET/POST utility
- Retry API calls
- Rate limit handling
- Pagination handling
- OAuth token refresh
- Basic auth
- API response validation
- Download file from URL
- SFTP download
- SFTP upload
- JDBC extract
- REST API extract
```

Common pattern:

```text
External API -> Fargate/Lambda -> raw S3 -> validation -> curated S3
```

---

# 25. Database extraction utilities

Useful when ingestion starts from relational databases.

Common functions:

```text
- Connect to PostgreSQL/MySQL/Oracle/SQL Server
- Run SELECT query
- Export result to CSV
- Export result to Parquet
- Incremental extract using updated_at
- Full extract
- Chunked extract
- Primary key pagination
- Store high-watermark
```

Example high-watermark:

```json
{
  "dataset": "customers",
  "lastSuccessfulUpdatedAt": "2026-05-15T10:00:00Z"
}
```

---

# 26. Data masking and security utilities

Useful for sensitive datasets.

Common functions:

```text
- Mask email
- Mask phone number
- Mask SSN
- Mask DOB
- Hash column
- Tokenize value
- Redact column
- Drop sensitive columns
- Detect possible PII
- Encrypt output
```

Examples:

```text
hari@example.com -> h***@example.com
123-45-6789 -> ***-**-6789
```

---

# 27. File splitting and merging utilities

Common functions:

```text
- Split large CSV by row count
- Split large CSV by file size
- Split by partition column
- Merge small CSV files
- Merge small Parquet files
- Compact small files
- Create one output file if needed
- Create multiple partitioned files for Athena
```

Useful when:

```text
- Lambda cannot process huge file
- Athena has too many tiny files
- Downstream wants one file per date
```

---

# 28. Duplicate handling utilities

Common functions:

```text
- Deduplicate by full row
- Deduplicate by primary key
- Keep latest by timestamp
- Keep first occurrence
- Write duplicate records to rejected path
- Generate duplicate report
```

Example rule:

```text
primary_key = order_id
sort_by = updated_at
keep = latest
```

---

# 29. Bad record handling

Support both strict and tolerant modes.

```text
strict mode:
  Any bad record fails the file.

tolerant mode:
  Good records go to curated.
  Bad records go to rejected path.
```

Rejected output example:

```text
s3://quarantine/orders/dt=2026-05-15/bad_records.csv
s3://quarantine/orders/dt=2026-05-15/error_report.json
```

Bad record example:

```json
{
  "rowNumber": 25,
  "column": "amount",
  "value": "abc",
  "error": "Expected decimal"
}
```

---

# 30. Audit report utilities

Every job should produce an audit report.

Common fields:

```text
- Job ID
- Input path
- Output path
- Source file size
- Source ETag
- Started time
- Completed time
- Duration
- Records read
- Records written
- Records rejected
- Status
- Error reason
- Schema version
- Code version/image tag
```

Example output path:

```text
s3://audit/orders/job-123/audit.json
```

---

# 31. Environment and runtime helpers

Useful when the same image runs in Lambda, ECS, Glue, and local development.

Common functions:

```text
- Detect runtime: lambda/glue/ecs/local
- Load environment name: dev/beta/prod
- Load AWS region
- Load AWS account ID
- Load image version
- Load git commit version
- Print runtime config at startup
- Validate required env vars
```

---

# 32. CLI commands to include

A CLI makes the image reusable across ECS tasks, local runs, CI/CD, and Step Functions command overrides.

## S3

```bash
ingestion s3 exists --path s3://bucket/key
ingestion s3 copy --from s3://a --to s3://b
ingestion s3 move --from s3://a --to s3://b
ingestion s3 list --prefix s3://bucket/raw/orders/
```

## File conversion

```bash
ingestion convert csv-to-parquet \
  --input s3://raw/file.csv \
  --output s3://curated/

ingestion convert excel-to-csv \
  --input s3://raw/file.xlsx \
  --sheet Orders \
  --output s3://staging/

ingestion convert json-to-parquet \
  --input s3://raw/file.json \
  --output s3://curated/
```

## Validation

```bash
ingestion validate file --input s3://raw/file.csv

ingestion validate schema \
  --input s3://raw/file.csv \
  --schema s3://schemas/orders.yaml

ingestion validate quality \
  --input s3://staging/file.parquet \
  --rules s3://rules/orders.yaml
```

## Athena

```bash
ingestion athena run --query-file s3://queries/count.sql

ingestion athena add-partition \
  --table orders \
  --partition dt=2026-05-15
```

## Glue Catalog

```bash
ingestion catalog add-partition \
  --database curated \
  --table orders \
  --path s3://curated/orders/dt=2026-05-15/
```

## SQS and SNS

```bash
ingestion sqs send --queue-url ... --payload payload.json

ingestion sns publish --topic-arn ... --message message.json
```

## Job state

```bash
ingestion status mark-started --job-id job-123
ingestion status mark-success --job-id job-123
ingestion status mark-failed --job-id job-123
```

## Backfill

```bash
ingestion backfill \
  --dataset orders \
  --start-date 2026-05-01 \
  --end-date 2026-05-15
```

## Manifest

```bash
ingestion manifest create \
  --prefix s3://raw/orders/ \
  --output s3://manifests/orders.json

ingestion manifest run \
  --manifest s3://manifests/orders.json
```

---

# 33. Common ingestion job templates

The Docker image can provide reusable job templates.

---

## 33.1 Template: S3 to S3 copy job

```text
Input S3 path
Validate object exists
Copy to target
Verify target exists
Write audit
Publish success/failure
```

---

## 33.2 Template: Excel to CSV job

```text
Read Excel
Validate sheet
Normalize headers
Convert to CSV
Write to staging
Validate row count
Move to curated
Write audit
```

---

## 33.3 Template: CSV to Parquet job

```text
Read CSV
Validate schema
Clean data
Write Parquet
Update Glue partition
Run Athena row count
Publish success
```

---

## 33.4 Template: Queue-driven ingestion

```text
Read SQS message
Parse input path
Acquire lock
Process file
Update status
Delete message
```

---

## 33.5 Template: Backfill job

```text
Read date range
List S3 files
Generate manifest
Process each file
Track success/failure
Write summary
```

---

# 34. Recommended packages/libraries

## Python-based image

```text
boto3
pandas
pyarrow
openpyxl
xlrd, if old .xls support is needed
fastparquet, optional
pydantic
pyyaml
jsonschema
awswrangler
requests
tenacity
python-dateutil
s3fs, optional
great-expectations, optional
```

For most AWS data ingestion jobs, Python is usually the most convenient because the file-processing and data libraries are mature and easy to use.

## Java-based image

```text
AWS SDK v2
Apache POI for Excel
Jackson for JSON
OpenCSV
Apache Commons CSV
Parquet libraries
Avro libraries
Resilience4j for retries
Log4j/SLF4J structured logging
```

Java is useful if the organization already has a strong Java ecosystem or if the ingestion package needs to align with existing internal Java services.

---

# 35. Recommended Docker image design

Do not create one giant script. Create a reusable package plus CLI.

```text
Docker image:
  /app/ingestion_common/
  /app/jobs/
  /app/configs/
  /app/entrypoint.sh
```

Entrypoint:

```bash
python -m ingestion_common.cli "$@"
```

Example Docker run:

```bash
docker run ingestion-common:latest \
  convert csv-to-parquet \
  --input s3://raw/orders/file.csv \
  --output s3://curated/orders/dt=2026-05-15/
```

For ECS Fargate, Step Functions can pass command overrides:

```json
{
  "command": [
    "convert",
    "excel-to-csv",
    "--input",
    "s3://raw/file.xlsx",
    "--output",
    "s3://staging/file.csv"
  ]
}
```

---

# 36. Must-have first version

Build these first:

```text
1. S3 utilities
2. Config loader
3. Structured logger
4. SQS parser
5. DynamoDB job status tracker
6. Idempotency manager
7. CSV reader/writer
8. Excel reader/writer
9. Parquet writer
10. Schema validator
11. Data quality validator
12. Athena query runner
13. Glue Catalog partition updater
14. SNS notifier
15. Retry utility
16. Audit report writer
17. Quarantine handler
18. Backfill manifest runner
```

This gives you a strong common ingestion foundation.

---

# 37. Suggested names

Possible Docker image/package names:

```text
data-ingestion-toolkit
aws-ingestion-common
ingestion-runner
data-pipeline-utils
lake-ingestion-toolkit
s3-ingestion-worker
common-etl-runner
ingestion-base-image
aws-ingestion-toolkit
data-ingestion-worker
```

Recommended names:

```text
aws-ingestion-toolkit
```

or:

```text
data-ingestion-worker
```

---

# 38. Final capability map

```text
Common Docker image should provide:

S3:
  read, write, copy, move, list, archive, quarantine

Formats:
  csv, excel, json, parquet, xml, gzip, zip

Validation:
  file, schema, row count, null, duplicate, enum, regex, date, numeric

Transformation:
  rename, cast, normalize, partition, dedupe, mask, split, merge, compact

Queues:
  SQS parse/send/delete/retry/DLQ helpers

Notifications:
  SNS success/failure/warning

Catalog:
  Glue table/partition helpers

Athena:
  start query, poll, results, validation queries

State:
  DynamoDB job status, idempotency, locks, retry count

Backfill:
  manifest generation, replay, failed-only reprocess

Observability:
  JSON logs, CloudWatch metrics, audit report, alerts

Security:
  Secrets Manager, SSM, KMS, masking, no-secret logging

Runtime:
  Lambda/ECS/Glue/local compatible CLI
```

---

# 39. Practical recommendation

The biggest value of this common Docker image is not only format conversion.

The real value is standard behavior across all ingestion jobs:

```text
- Same logging format
- Same job status tracking
- Same retry handling
- Same idempotency logic
- Same quarantine process
- Same audit report format
- Same schema validation pattern
- Same data quality report pattern
- Same Athena query runner
- Same Glue Catalog updater
- Same way to run backfills
```

Recommended AWS pattern:

```text
S3 -> SQS -> Lambda/Step Functions
Step Functions -> ECS Fargate for this Docker image
Step Functions -> Glue for big Spark jobs
Output -> S3 curated Parquet
Catalog -> Glue Data Catalog
Query -> Athena
Failures -> DLQ + quarantine + SNS alert
Status -> DynamoDB
```

For the common Docker image specifically:

```text
Use it heavily in ECS Fargate.

Use it in Lambda as a container image only when the job fits Lambda limits.

Use it around Glue as helper logic for:
  - config
  - validation
  - catalog updates
  - status tracking
  - audit reports

Use Glue itself for:
  - distributed processing
  - large CSV/JSON to Parquet conversion
  - compaction
  - joins
  - large-scale transformations
```

---

# 40. First implementation roadmap

## Phase 1: Foundation

```text
- S3 helper
- Config loader
- JSON logger
- Retry helper
- Status tracker
- CLI skeleton
```

## Phase 2: File processing

```text
- CSV reader/writer
- Excel reader
- JSON reader
- Parquet writer
- Compression support
```

## Phase 3: Validation

```text
- File validation
- Schema validation
- Data quality rules
- Bad record report
- Quarantine handler
```

## Phase 4: AWS integrations

```text
- SQS parser
- SNS notifier
- Athena query runner
- Glue Catalog updater
- Secrets Manager/SSM helper
```

## Phase 5: Production readiness

```text
- Idempotency lock
- Backfill runner
- Manifest generator
- Checkpoint manager
- Metrics
- Alerts
- Audit reports
```

---

# 41. Example common job flow

```text
1. Receive SQS message with S3 input path.
2. Parse job config.
3. Create job ID.
4. Acquire idempotency lock.
5. Mark job as PROCESSING in DynamoDB.
6. Read input file from S3.
7. Validate file type and size.
8. Validate schema.
9. Run data quality checks.
10. Convert to target format.
11. Write output to staging path.
12. Validate output row count.
13. Move/copy output to curated path.
14. Add Glue partition.
15. Run Athena validation query.
16. Write audit report.
17. Mark job as SUCCEEDED.
18. Publish SNS success notification.
19. Delete SQS message.
```

Failure flow:

```text
1. Catch error.
2. Classify as retryable or non-retryable.
3. Update retry count.
4. Move bad input to quarantine if needed.
5. Write error report.
6. Mark job as FAILED or QUARANTINED.
7. Publish SNS failure notification.
8. Let SQS retry or send to DLQ.
```

---

# 42. Final short version

Build the Docker image as a **common ingestion toolkit**, not as one specific job.

The image should have reusable commands and modules for:

```text
S3 operations
File conversion
Schema validation
Data quality
SQS/SNS
Athena
Glue Catalog
DynamoDB status tracking
Idempotency
Retry
Backfill
Manifest processing
Audit reports
Logging
Metrics
Alerts
Secrets
Runtime detection
```

This will allow multiple ingestion jobs to share the same reliable foundation instead of each job implementing its own version of S3 reading, validation, retries, logging, and error handling.
