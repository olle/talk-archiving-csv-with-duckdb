Data Archiving With DuckDB
--------------------------

* Give a very short and incomplete introduction to DuckDB
* Describe our special use-case for archiving data as CVS files
* Outline ideas and features for future use-cases

## What is DuckDB?

<img src="img/DuckDB_stack-lightmode.png" />

* Discovered on Podcasts 2022-2024, "Thoughtworks Technology Podcast", "Software Engineering Daily"
* Created by Dr. Mark Raasveldt & Dr. Hannes Mühleisen at the Centrum Wiskunde & Informatica (CWI), Amsterdam
* https://github.com/duckdb/duckdb
* FOSS, MIT license, DuckDB Foundation
* DuckDB Labs - support and consultancy services
* DuckLake - integrated data lake and catalog format

### An open-source, in-process analytical database (OLAP). Often called "SQLite for Analytics."

{{image: 2x2 matrix, X: OLTP, OLAP, y: embedded, server}}

* Single binary library, embedded in your application, no server
* Fast columnar storage and parallel processing for fast analysis on large datasets.
* Simple zero configuration; supports standard SQL out of the box.
* Portable: Single db's `.duckdb` file (easy to share, version control, or move).
* Best for:
    * Data science & exploration in Jupyter Notebooks.
    * Local development and testing environments.
    * Lightweight ETL pipelines (processing CSV/Parquet files).
    * Embedded reporting tools within applications.
* Not for: High-volume transactional workloads

## Our use-case: archiving data

* Rows and rows of JSON data
* ~85GB in total in 2026-04, now ~24GB
* Not "big-data", but steady growth
* Business cases only relevant for 1-3 months
* Archive for audit or analysis
* Control DB storage usage

### A declarative solution with `COPY...TO`

* It's just SQL
* DuckDB is a JDBC driver, `DriverManager.getConnection("jdbc:duckdb:")`
* Custom `DuckDbJdbcTemplate extends NamedParameterJdbcTemplate`, Spring-style (AMA)
* PostgreSQL DB extension `INSTALL, LOAD, ATTACH db`
* S3 storage extension `INSTALL, LOAD`
* Fully declarative archiving query `COPY (SELECT... FROM db) TO 's3://...'`

#### Feature 1: CSV format

* Target user friendly, Excel everywhere
* Simple stupid format
* Flawless DuckDB support!
* Fully declarative: `FORMAT csv`

#### Feature 2: Partitioned Writes

* Hive partitioned folder structure
* Fully declarative `PARTITION_BY (year, month, date)`
* No overwrites `APPEND true`
* `year=2025/month=6/date=2025-06-11/`

#### Feature 3: Gzip compression

* Built into DuckDB
* Fully declarative: `COMPRESSION gzip`
* For our mostly similar row-data, JSON, around 10:1 compression

#### Feature 4: Filename pattern

* Of course, declarative: `FILENAME_PATTERN 'filename_{uuidv7}'`
* UUIDv7 support
* Timestamp preserved in filename

### Clear semantics, easy to maintain

```
COPY
  ( SELECT year, month, date, * FROM db.data WHERE ... )
TO 's3://storage/'
  (
    FORMAT csv,
    PARTITION_BY (year, month, date),
    APPEND true,
    COMPRESSION gzip,
    FILENAME_PATTERN 'data_{uuidv7}',
    FILE_EXTENSION 'csv.gz'
  );
```

### Fallback: fall back to imperative

* Query data with JDBC
* Group by year, month, date
* MinIO S3 client
* Create folders
* Generate filenames
* Compress with gzip
* Write CSVs
* ...possible, not complex, but not comfortable.

## Out of scope features, outlook in the future

* Reviving data from the archive
* Querying the data
* CSV schema changes (add/remove columns)

### Challenge: Cost of reading

* S3 has almost 4GB in 64k objects
* Naive `SELECT COUNT(*) FROM read_csv('s3://storage/')` takes 9m
* Grew from 4m -> 9m in a month
* We keep an index/counts in the DB
* Assume separate ETL work for other use-cases

### Feature: CSV schema changes

* DuckDB can handle _faulty_ CSV files
* Rich `ignore_errors` option
* Overcome differences `union_by_name`
* Expecting ETL and data-cleaning work

## Trouble: Hive partitioning RAM usage

* Probable hive partitioning bug, GitHub: duckdb/duckdb #11817
* Pain and suffering when scaling up
* High resource use: CPU limit 8, RAM 16GB
* Nightly runs only
* Archiving <2m, limit 5000 PK * 20-50 rows

## Conclusion

* Fair complexity trade-off: custom JDBC template, custom SQL dialect
* No pressure on application or data, it's just SQL, no tangle
* Works just fine, supply-chain is Maven dependency, easy, well-known
* Version v1.5.2.0, seems stable (bugs are stable)
* Great tool to get to know, to learn, many other use-cases

Thanks!