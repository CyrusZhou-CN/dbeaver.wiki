<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
  - [Integrated database drivers](#integrated-database-drivers)
  - [Extended Enterprise Edition features](#extended-enterprise-edition-features)
- [Subscription model](#subscription-model)
  - [Supported databases](#supported-databases)
    - [SQL databases](#sql-databases)
    - [Non-SQL databases](#non-sql-databases)
<!-- END doctoc -->


### Overview

[DBeaver Enterprise Edition](https://dbeaver.com/dbeaver-enterprise/) builds upon the features of the Community
and [Lite editions](Lite-Edition) by offering advanced capabilities tailored for businesses. This edition includes
comprehensive SQL script editing, advanced data management, enhanced visualization options, and extensive database
administration tools.

#### Integrated database drivers

Enterprise Edition includes a comprehensive set of JDBC drivers and support for a versatile ODBC driver, offering
seamless connectivity to a wide range of databases without the need for separate downloads and configurations. For
additional details on utilizing the ODBC driver, please consult the
[ODBC-JDBC Driver](ODBC-JDBC-Driver) article.

#### Extended Enterprise Edition features

The Enterprise Edition expands on the functionalities of the Community
and [Lite Editions](Lite-Edition#extended-lite-edition-features) by incorporating a unique set of features tailored
for the advanced requirements of large-scale operations:

- **Data import/export**
  - **Data migration tools**: Provides tools for efficient data migration between different databases or
    systems. [Learn more](Data-migration)
  - **Backup and Restore**: Offers functionalities for backing up and restoring databases, ensuring data
    safety. [Learn more](Backup-Restore)

- **Data visualization**
  - **Server health monitoring**: Enables monitoring of server health and performance through
    dashboards. [Learn more](Dashboards)
  - **Tableau integration**: Facilitates integration with Tableau for advanced data visualization and
    analysis. [Learn more](Tableau-integration-in-DBeaver)

- **Query development**
  - **SQL debugger for PostgreSQL**: Offers a SQL debugger specifically designed for PostgreSQL, aiding in query
    development and troubleshooting. [Learn more](PGDebugger)
  - **Mock data generation**: Provides tools for generating mock data, useful for testing and development
    purposes. [Learn more](Mock-Data-Generation-in-DBeaver)
  - **Version control integration**: Supports integration with version control systems for collaborative development and
    history tracking. [Learn more](Project-team-work)
  - **Liquibase integration**: Enables database schema changes tracking and management using
    Liquibase. [Learn more](Using-Liquibase-in-DBeaver)

- **Database administration**
  - **Task manager**: A tool for managing and monitoring database tasks, enhancing productivity and
    organization. [Learn more](Task-Management)
  - **Task scheduler**: Allows for scheduling database tasks, automating routine
    operations. [Learn more](Task-Scheduler)
  - **Entity relationship diagrams edit mode**: Provides functionalities for editing entity-relationship diagrams,
    aiding in database design. [Learn more](Edit-mode)
  - **Data comparison**: Offers tools for comparing data across databases or within different parts of the same
    database. [Learn more](Data-compare)

### Subscription model

DBeaver Enterprise Edition is offered as an annual subscription, which can be renewed to continue receiving updates and
support.

By opting for Enterprise Edition, users not only get access to advanced features but also contribute to the ongoing
development and improvement of the DBeaver Community Edition.

[Discover more about DBeaver Enterprise Edition and subscribe](https://dbeaver.com/dbeaver-enterprise/).

#### Supported databases

The Enterprise Edition provides support for a wide range of databases. The table below details these databases, indicating
whether the driver is pre-downloaded and if enhanced features are supported in this edition compared to the Community
Edition.

##### SQL databases

| Database name                     | Pre-downloaded driver | Enhanced features compared to the Community Edition |
|-----------------------------------|:---------------------:|:---------------------------------------------------:|
| **Altibase**                      |          No           |                         No                          |
| **Apache Arrow**                  |          Yes          |                         No                          |
| **Apache Calcite Avatica**        |          Yes          |                         Yes                         |
| **Apache Kylin**                  |          No           |                         No                          |
| **Azure Databricks**              |          No           |                         Yes                         |
| **Azure SQL Server**              |          Yes          |                         Yes                         |
| **Babelfish via TDS (beta)**      |          Yes          |                         Yes                         |
| **CUBRID**                        |          No           |                         Yes                         |
| **Cache**                         |          Yes          |                         No                          |
| **ClickHouse**                    |          Yes          |                         No                          |
| **ClickHouse (Legacy)**           |          Yes          |                         Yes                         |
| **CloudSQL - MySQL**              |          Yes          |                         No                          |
| **CloudSQL - PostgreSQL**         |          Yes          |                         Yes                         |
| **CloudSQL - SQL Server**         |          Yes          |                         Yes                         |
| **CockroachDB**                   |          Yes          |                         No                          |
| **CrateDB**                       |          Yes          |                         No                          |
| **CrateDB (Legacy)**              |          No           |                         No                          |
| **Dameng**                        |          Yes          |                         No                          |
| **Data Virtuality**               |          Yes          |                         No                          |
| **Db2 for IBM i**                 |          Yes          |                         Yes                         |
| **Db2 for LUW**                   |          Yes          |                         No                          |
| **Db2 for z/OS**                  |          Yes          |                         Yes                         |
| **Denodo 8**                      |          Yes          |                         No                          |
| **Derby Embedded**                |          Yes          |                         No                          |
| **Derby Server**                  |          Yes          |                         No                          |
| **Dremio**                        |          Yes          |                         No                          |
| **DuckDB**                        |          Yes          |                         No                          |
| **EDB**                           |          Yes          |                         Yes                         |
| **Exasol**                        |          Yes          |                         Yes                         |
| **Firebird**                      |          Yes          |                         Yes                         |
| **Fujitsu Enterprise Postgres**   |          Yes          |                         Yes                         |
| **Google AlloyDB**                |          Yes          |                         No                          |
| **Google Cloud Spanner**          |          Yes          |                         Yes                         |
| **Greenplum**                     |          Yes          |                         Yes                         |
| **H2 Embedded**                   |          Yes          |                         Yes                         |
| **H2 Embedded V.2**               |          Yes          |                         No                          |
| **H2 Server**                     |          Yes          |                         Yes                         |
| **H2GIS Embedded**                |          Yes          |                         No                          |
| **H2GIS Server**                  |          Yes          |                         No                          |
| **HANA**                          |          Yes          |                         Yes                         |
| **HSQL Embedded**                 |          Yes          |                         No                          |
| **HSQL Server**                   |          Yes          |                         No                          |
| **Informix**                      |          Yes          |                         Yes                         |
| **Ingres**                        |          Yes          |                         No                          |
| **InterSystems IRIS**             |          Yes          |                         No                          |
| **JDBCX**                         |          Yes          |                         No                          |
| **Jennifer**                      |          Yes          |                         No                          |
| **Kognitio**                      |          Yes          |                         No                          |
| **MS Access (UCanAccess)**        |          Yes          |                         No                          |
| **MariaDB**                       |          Yes          |                         Yes                         |
| **Materialize**                   |          Yes          |                         No                          |
| **MaxDB**                         |          Yes          |                         No                          |
| **Mimer SQL**                     |          Yes          |                         No                          |
| **MonetDB**                       |          No           |                         No                          |
| **MySQL**                         |          Yes          |                         Yes                         |
| **MySQL 5 (Legacy)**              |          Yes          |                         Yes                         |
| **NDB Cluster**                   |          Yes          |                         No                          |
| **NetSuite**                      |          No           |                         Yes                         |
| **Netezza**                       |          Yes          |                         Yes                         |
| **NuoDB**                         |          Yes          |                         No                          |
| **ODBC**                          |          No           |                         Yes                         |
| **OceanBase**                     |          Yes          |                         No                          |
| **Ocient**                        |          Yes          |                         No                          |
| **OmniSci (formerly MapD)**       |          No           |                         No                          |
| **OpenEdge**                      |          No           |                         No                          |
| **OpenSearch**                    |          Yes          |                         Yes                         |
| **Oracle**                        |          Yes          |                         Yes                         |
| **Pervasive SQL**                 |          No           |                         No                          |
| **PostgreSQL**                    |          Yes          |                         Yes                         |
| **PrestoDB**                      |          Yes          |                         No                          |
| **PrestoSQL**                     |          No           |                         No                          |
| **Raima**                         |          Yes          |                         No                          |
| **Redshift**                      |          Yes          |                         Yes                         |
| **RisingWave**                    |          Yes          |                         No                          |
| **SAP ASE jConnect**              |          Yes          |                         No                          |
| **SQL Server**                    |          Yes          |                         Yes                         |
| **SQL Server (Old driver, jTDS)** |          Yes          |                         Yes                         |
| **SQLite**                        |          Yes          |                         Yes                         |
| **SQLite Crypt**                  |          Yes          |                         Yes                         |
| **SQream DB**                     |          No           |                         No                          |
| **Salesforce**                    |          No           |                         No                          |
| **Salesforce CDP**                |          Yes          |                         No                          |
| **SingleStore**                   |          No           |                         Yes                         |
| **Snowflake**                     |          No           |                         Yes                         |
| **StarRocks**                     |          Yes          |                         No                          |
| **Sybase jConnect**               |          Yes          |                         Yes                         |
| **Sybase jTDS**                   |          Yes          |                         Yes                         |
| **Teradata**                      |          Yes          |                         Yes                         |
| **TiDB**                          |          Yes          |                         No                          |
| **Trino**                         |          Yes          |                         No                          |
| **Vertica**                       |          Yes          |                         Yes                         |
| **Virtuoso**                      |          Yes          |                         No                          |
| **Yellowbrick**                   |          Yes          |                         No                          |
| **YugabyteDB**                    |          Yes          |                         No                          |

##### Non-SQL databases

| Database name                 | Pre-downloaded driver | Enhanced features compared to the Community Edition |
|-------------------------------|:---------------------:|:---------------------------------------------------:|
| **Apache Drill**              |          Yes          |                         Yes                         |
| **Apache Hive**               |          Yes          |                         Yes                         |
| **Apache Ignite**             |          Yes          |                         No                          |
| **Apache Kyuubi**             |          No           |                         No                          |
| **Apache Phoenix**            |          Yes          |                         No                          |
| **Apache Spark**              |          Yes          |                         No                          |
| **Athena**                    |          Yes          |                         Yes                         |
| **CSV**                       |          Yes          |                         No                          |
| **Cassandra**                 |          Yes          |                         Yes                         |
| **Cloudera Impala**           |          No           |                         No                          |
| **CosmosDB (Cassandra)**      |          No           |                         No                          |
| **CosmosDB (MongoDB)**        |          Yes          |                         Yes                         |
| **CouchDB**                   |          Yes          |                         No                          |
| **Couchbase**                 |          Yes          |                         No                          |
| **Couchbase 5+**              |          Yes          |                         No                          |
| **DBF**                       |          Yes          |                         No                          |
| **DocumentDB**                |          Yes          |                         No                          |
| **DynamoDB**                  |          Yes          |                         No                          |
| **Elasticsearch**             |          Yes          |                         Yes                         |
| **Firestore**                 |          No           |                         No                          |
| **Gemfire XD**                |          No           |                         No                          |
| **Google BigQuery**           |          Yes          |                         No                          |
| **Google Cloud Bigtable**     |          Yes          |                         No                          |
| **InfluxDB**                  |          Yes          |                         No                          |
| **InfluxDB 2**                |          Yes          |                         No                          |
| **InfluxDB 3**                |          Yes          |                         Yes                         |
| **Keyspaces**                 |          Yes          |                         No                          |
| **Machbase**                  |          Yes          |                         No                          |
| **MongoDB**                   |          Yes          |                         Yes                         |
| **Neo4j**                     |          Yes          |                         No                          |
| **Neptune**                   |          Yes          |                         No                          |
| **Open Distro Elasticsearch** |          No           |                         Yes                         |
| **OrientDB**                  |          Yes          |                         No                          |
| **Redis**                     |          Yes          |                         No                          |
| **ScyllaDB**                  |          No           |                         No                          |
| **SnappyData**                |          No           |                         No                          |
| **Solr**                      |          No           |                         No                          |
| **TDengine**                  |          No           |                         Yes                         |
| **TDengine Cloud**            |          No           |                         Yes                         |
| **TimescaleDB**               |          Yes          |                         No                          |
| **Timestream**                |          Yes          |                         No                          |
| **Yugabyte CQL**              |          Yes          |                         No                          |