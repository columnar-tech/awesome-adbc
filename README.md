# Awesome ADBC

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome [ADBC](https://arrow.apache.org/adbc/current/index.html) (Arrow Database Connectivity) drivers, tools, and resources.

## Contents

- [Official](#official)
- [Drivers](#drivers)
- [Tools](#tools)
- [Integrations](#integrations)
- [Resources](#resources)
  - [Articles](#articles)
  - [Examples](#examples)
  - [Videos](#videos)
- [Community Bindings](#community-bindings)

## Official

- [Documentation](https://arrow.apache.org/adbc/current/index.html) - Official ADBC documentation maintained by the Apache Arrow project.
- [Repository](https://github.com/apache/arrow-adbc) - Official ADBC source code repository hosted under the Apache Software Foundation.

## Drivers

- [Amazon Athena](https://github.com/adbc-drivers/amazon-athena) - ADBC driver for Amazon Athena.
- [Amazon Redshift](https://github.com/adbc-drivers/redshift) - ADBC driver for Amazon Redshift developed by Columnar.
- [Apache Cassandra](https://github.com/adbc-drivers/cassandra) - ADBC driver for Apache Cassandra developed by the ADBC Driver Foundry.
- [Apache DataFusion](https://github.com/adbc-drivers/datafusion) - ADBC driver for Apache DataFusion developed by the ADBC Driver Foundry.
- [Apache Druid](https://github.com/adbc-drivers/druid) - ADBC driver for Apache Druid developed by the ADBC Driver Foundry.
- [Apache Spark](https://github.com/adbc-drivers/spark) - ADBC driver for Apache Spark developed by the ADBC Driver Foundry.
- [Arrow Flight SQL](https://github.com/apache/arrow-adbc/tree/main/c/driver/flightsql) - ADBC driver for Apache Arrow Flight SQL developed under the Apache Software Foundation.
- [BigQuery](https://github.com/adbc-drivers/bigquery) - ADBC driver for BigQuery developed by the ADBC Driver Foundry.
- [chDB](https://clickhouse.com/docs/chdb/install/adbc) - ADBC driver for chDB developed by ClickHouse, Inc.
- [ClickHouse](https://github.com/ClickHouse/adbc_clickhouse) - ADBC driver for ClickHouse developed by ClickHouse, Inc.
- [Databricks](https://github.com/adbc-drivers/databricks) - ADBC Driver for Databricks developed by the ADBC Driver Foundry.
- [DuckDB](https://duckdb.org/docs/current/clients/adbc) - ADBC driver for DuckDB developed by the DuckDB Foundation.
- [DuckDB Quack](https://github.com/adbc-drivers/quack) - ADBC driver for DuckDB Quack developed by the ADBC Driver Foundry.
- [Exasol](https://github.com/exasol-labs/exarrow-rs) - ADBC driver for Exasol developed by Exasol Labs.
- [Firebolt](https://github.com/adbc-drivers/firebolt) - ADBC driver for Firebolt developed by the ADBC Driver Foundry.
- [IBM Db2](https://github.com/adbc-drivers/db2) - ADBC driver for IBM Db2.
- [Kinetica](https://github.com/adbc-drivers/kinetica) - ADBC driver for Kinetica developed by Kinetica DB, Inc.
- [MariaDB](https://github.com/adbc-drivers/mariadb) - ADBC driver for MariaDB developed by the ADBC Driver Foundry.
- [Microsoft SQL Server](https://github.com/adbc-drivers/mssql) - ADBC driver for Microsoft SQL Server developed by Columnar.
- [MotherDuck](https://github.com/adbc-drivers/motherduck) - ADBC driver for MotherDuck developed by the ADBC Driver Foundry with support from MotherDuck.
- [MySQL](https://github.com/adbc-drivers/mysql) - ADBC Driver for MySQL developed by the ADBC Driver Foundry.
- [Oracle Database](https://github.com/adbc-drivers/oracle) - ADBC driver for Oracle Database developed by the ADBC Driver Foundry.
- [PostgreSQL](https://github.com/apache/arrow-adbc/tree/main/c/driver/postgresql) - ADBC driver for PostgreSQL developed under the Apache Software Foundation.
- [Presto](https://github.com/adbc-drivers/presto) - ADBC Driver for Presto developed by the ADBC Driver Foundry.
- [SingleStore](https://github.com/singlestore-labs/singlestore-adbc-connector) - ADBC driver for SingleStore developed by SingleStore.
- [Snowflake](https://github.com/adbc-drivers/snowflake) - ADBC driver for Snowflake developed under the Apache Software Foundation.
- [SQLite](https://github.com/apache/arrow-adbc/tree/main/c/driver/sqlite) - ADBC driver for SQLite developed under the Apache Software Foundation.
- [Trino](https://github.com/adbc-drivers/trino) - ADBC Driver for Trino developed by the ADBC Driver Foundry.

## Tools

- [databow](https://github.com/columnar-tech/databow) - Command-line tool for querying databases via ADBC.
- [dbc](https://docs.columnar.tech/dbc/) - Command-line tool for installing and managing ADBC drivers.
- [dbt Core v2](https://docs.getdbt.com/docs/dbt-versions/core-upgrade/upgrading-to-v2?version=2.0) - Open source data transformation tool.
- [dbt Fusion engine](https://docs.getdbt.com/docs/fusion) - The next-generation engine for dbt.
- [dlt](https://dlthub.com/docs/intro) - Open source Python library that makes data loading easy.
- [Harlequin](https://harlequin.sh/) - SQL IDE for your teminal.
- [Microsoft Fabric](https://www.microsoft.com/en-us/microsoft-fabric/) - Microsoft's end‑to‑end data platform.
- [Microsoft Power BI](https://www.microsoft.com/en-us/power-platform/products/power-bi/) - Microsoft's business analytics platform.
- [Observable](https://observablehq.com/) - Lightweight documents that let you think, explore, and explain with code.
- [pandas](https://pandas.pydata.org/) - Open source data analysis and manipulation tool.
- [Polars](https://docs.pola.rs/) - Blazingly fast DataFrame library for manipulating structured data.
- [Sling](https://docs.slingdata.io/) - CLI tool that extracts data from a source and loads it in a target.

## Integrations

- [Apache DataFusion](https://github.com/datafusion-contrib/datafusion-table-providers/) - ADBC table provider for DataFusion.
- [Dagster](https://docs.dagster.io/integrations/libraries/adbc) - ADBC resource for Dagster.
- [DuckDB](https://duckdb.org/community_extensions/extensions/adbc) - DuckDB extension for DuckDB.

## Resources

### Articles

- [Introducing ADBC: Database Access for Apache Arrow](https://arrow.apache.org/blog/2023/01/05/introducing-arrow-adbc/) - Apache Arrow Blog post by the Apache Arrow PMC.
- [How the Apache Arrow Format Accelerates Query Result Transfer](https://arrow.apache.org/blog/2025/01/10/arrow-result-transfer/) - Apache Arrow Blog post by Ian Cook, David Li, and Matt Topol.
- [Data Wants to Be Free: Fast Data Exchange with Apache Arrow](https://arrow.apache.org/blog/2025/02/28/data-wants-to-be-free/) - Apache Arrow Blog post by Ian Cook, David Li, and Matt Topol.
- [Fast Streaming Inserts in DuckDB with ADBC](https://arrow.apache.org/blog/2025/03/10/fast-streaming-inserts-in-duckdb-with-adbc/) - Apache Arrow Blog post by Loïc Alleyne.
- [DuckDB ADBC – Zero-Copy Data Transfer via Arrow Database Connectivity](https://duckdb.org/2023/08/04/adbc) - DuckDB Engineering Blog post by Pedro Holanda.
- [Arrow Database Connectivity (ADBC) Support for Snowflake](https://medium.com/snowflake/arrow-database-connectivity-adbc-support-for-snowflake-7bfb3a2d9074) - Snowflake Engineering Blog post on the ADBC driver and cross-language use cases.
- [A Deep Dive into ADBC Driver Optimization](https://columnar.tech/blog/adbc-driver-optimization-deep-dive/) - Columnar Blog post on performance engineering across BigQuery, SQL Server, MySQL, and Trino drivers.
- [Announcing the ADBC Driver Foundry](https://adbc-drivers.org/2025/10/29/announcing-adbc-driver-foundry.html) - ADBC Driver Foundry Blog post on the federated driver-development effort.

### Examples

- [ADBC Quickstarts](https://github.com/columnar-tech/adbc-quickstarts) - Simple examples showing how to use ADBC with various databases and query engines.
- [Columnar Cookbook](https://cookbook.columnar.tech/) - Recipes for database connectivity and data interchange with Arrow and ADBC.

### Videos

- [Making Moves with Arrow Data: Introducing Arrow Database Connectivity (ADBC)](https://www.youtube.com/watch?v=ot_lOcBCaH4) - Data Council talk by Matt Topol.
- [Where We’re Going, We Don’t Need Rows: Columnar Data Connectivity with Apache Arrow ADBC](https://www.youtube.com/watch?v=TjlmNGNx77E) - CMU Database Group seminar by Ian Cook.
- [From ODBC to ADBC: Modernizing the Data Stack for AI and Analytics](https://www.youtube.com/watch?v=j75BIlqzhUk) - The Joe Reis Show episode with Ian Cook.
- [ODBC Takes an Arrow to the Kne](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4803-odbc-takes-an-arrow-to-the-knee/) - FOSDEM talk by Matt Topol.
- [Machine Learning with ADBC, DuckDB, and XGBoost](https://www.youtube.com/watch?v=J6CawwGwdyk) - Hands-on walkthrough showing an Arrow-native ML pipeline.
- [IO + SQL + ADBC Drivers](https://www.youtube.com/watch?v=ZL9n1nrVUcQ) - Talk by Will Ayd on practical SQL and type-safety-oriented driver usage.

## Community Bindings

- [Elixir `adbc`](https://github.com/elixir-explorer/adbc) - Apache Arrow ADBC bindings for Elixir, maintained in the Explorer ecosystem.
