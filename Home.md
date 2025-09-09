<!-- META products: [CE, LE, EE, UE] -->
<!-- DOCTOC SKIP -->
# About DBeaver

DBeaver is a universal database management tool for anyone who needs to work with data professionally.

<div align="center"><img src="images/dbeaver-head.png" width="300"/></div>

With DBeaver, you can manipulate your data as if working in a regular spreadsheet, create analytical reports from
records across various data storages, and export information in the desired format. For advanced database users, DBeaver
offers a powerful SQL editor, extensive administration features, tools for data and schema migration, database
connection session monitoring, and much more.

Focused on usability, DBeaver offers:

* Intuitive and modern user interface
* Enterprise-grade security features
* Support for a wide range of databases
* Seamless integration with cloud data sources
* Compatibility with extensions for Excel, Git, and more
* AI-powered assistance
* Rich set of tools for database management and analytics
* Multiplatform support for Windows, macOS, and Linux

# Table of contents

* ## Getting started 
  * [First steps and basics](Getting-started)
  * [Installation guide](Installation)
  * [How to import license](How-to-Import-License)
  * [Application window overview](Application-Window-Overview)
  * [Basic operations](Basic-operations)
  * [FAQ](FAQ)

* ## Configure connection 
  * [Guide to creating database connections](Create-Connection)
  * [Disconnecting from database](Disconnect-from-Database)
  * [Editing database connection](Edit-Connection)
  * [Invalidating and reconnecting to database](Invalidate-and-Reconnect-to-Database)
  * [Shell commands](Working-with-Shell-Commands-in-DBeaver)
  * [Changing current user password](Change-current-user-password)
  * [Local client configuration](Local-Client-Configuration)
  * [Connection types](Connection-Types)
  * [Multiple datasource connections](Separate-Connections)
  * [Configure connection initialization settings](Configure-Connection-Initialization-Settings)
  * ### Network configuration settings 
    * [Network configuration](Network-configuration)
    * #### Connection network options 
      * [SSH configuration](SSH-Configuration)
      * ##### SSL 
        * [SSL configuration](SSL-Configuration)
        * [Manage truststore certificates](Managing-Truststore-Settings) ![](images/commercial.png)
        * [Import custom certificates](Import-SSL-Certificates)
        * [Oracle SSL configuration](SSL-Configuration-Oracle)
      * ##### Proxy 
        * [Proxy configuration](Proxy-configuration)
        * [Proxy configuration with system files](Proxy-configuration-with-system-files)
      * [Kubernetes configuration](Kubernetes-configuration) ![](images/commercial.png)
      * [AWS SSM configuration](AWS-SSM-Configuration) ![](images/commercial.png)
    * [Network profiles](Network-profiles)
  * ### Database authentication models 
    * [Authentication models overview](Database-authentication-models)
    * [Database native](Authentication-Database-Native)
    * [DBeaver profile](Authentication-DBeaver-profile) ![](images/commercial.png)
    * [Kerberos authentication](Kerberos-Authentication) ![](images/commercial.png)
    * [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) ![](images/commercial.png)
    * [Authentication MongoDB](Authentication-MongoDB) ![](images/commercial.png)
    * [PostgreSQL Pgpass](Authentication-PostgreSQL-Pgpass)
    * [PostgreSQL SSPI (Windows SSO)](Authentication-PostgreSQL-SSPI) ![](images/commercial.png)
    * [Oracle authentication models](Connecting-to-Oracle-databases)
    * [Authentication Salesforce](Authentication-Salesforce) ![](images/commercial.png)
    * [Mysql two-factor authentication](Authentication-MySQL-Two-factor) ![](images/commercial.png)
  * ### Cloud databases configuration 
    * #### Cloud Explorer tools 
      * [Cloud Explorer overview](Cloud-Explorer) ![](images/commercial.png)
      * [AWS Cloud Explorer](AWS-Cloud-Explorer) ![](images/commercial.png)
      * [Azure Cloud Explorer](Azure-Cloud-Explorer) ![](images/commercial.png)
      * [Google Cloud Explorer](Google-Cloud-Explorer) ![](images/commercial.png)
    * [Cloud Storage](Cloud-Storage) ![](images/commercial.png)
    * #### Cloud settings in DBeaver 
      * [Managing AWS permissions](AWS-Permissions) ![](images/commercial.png)
      * [Azure Permissions](Azure-Permissions) ![](images/commercial.png)
      * [Working with AWS SSO](AWS-SSO) ![](images/commercial.png)
      * [Working with Google Cloud Explorer SSO](GCP-SSO) ![](images/commercial.png)
      * [AWS credentials](AWS-Credentials) ![](images/commercial.png)
      * [Google Cloud Explorer credentials](GCP-Credentials) ![](images/commercial.png)
  * ### Driver settings 
    * [Database drivers](Database-drivers)
    * [File-based driver properties](File-based-driver-properties) ![](images/commercial.png)
    * [How to add additional artifacts to the driver](How-to-add-additional-artifacts-to-the-driver)
    * [ODBC JDBC driver](ODBC-JDBC-Driver) ![](images/commercial.png)
    * [Deprecated legacy ODBC driver](Deprecated-legacy-ODBC-driver)
    * [JDBC time zones](JDBC-Time-Zones)
    * [JDBC tracing](JDBC-Tracing)
  * ### Security in DBeaver 
    * [Security in DBeaver PRO](Security-in-DBeaver-PRO) ![](images/commercial.png)
    * #### Password secure storage 
      * [Password secure storage overview](Security)
      * [Master password](Managing-Master-Password) ![](images/commercial.png)
      * [Automation (console) security](Automation-Security) ![](images/commercial.png)
      * [Integrated security](Integrated-Security)
    * [Secret Providers](Secret-Providers) ![](images/commercial.png)

* ## Databases support
  * ### Classic 
    * [Apache Hive](Apache-Hive)
    * [Cassandra](Cassandra) ![](images/commercial.png)
    * [ClickHouse](Clickhouse)
    * [Couchbase](Couchbase) ![](images/commercial.png)
    * [Database driver IBM Db2](Database-driver-IBM-Db2)
    * [Greenplum](Database-driver-Greenplum)
    * [InfluxDB](InfluxDB) ![](images/commercial.png)
    * [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server)
    * [MongoDB](MongoDB) ![](images/commercial.png)
      * [MongoDB authentication](Authentication-MongoDB) ![](images/commercial.png)
    * [MySQL](Database-driver-MySQL)
      * [Mysql two-factor authentication](Authentication-MySQL-Two-factor) ![](images/commercial.png)
    * [Netezza](Database-driver-Netezza)
    * [Oracle](Oracle)
      * [Oracle authentication models](Connecting-to-Oracle-databases)
      * [Oracle SQL Plus script execution](SQL-Plus-Script-Execution)
    * [PostgreSQL](Database-driver-PostgreSQL)
      * [Arrays](PostgreSQL-Arrays)
      * [Extensions](PostgreSQL-Extensions)
      * [Pgpass authentication](Authentication-PostgreSQL-Pgpass)
      * [SSPI authentication (Windows SSO)](Authentication-PostgreSQL-SSPI) ![](images/commercial.png)
    * [Redis](Redis) ![](images/commercial.png)
    * [Salesforce](Database-driver-Salesforce) ![](images/commercial.png)
      * [Salesforce authentication](Authentication-Salesforce) ![](images/commercial.png)
    * [Teradata](Database-driver-Teradata)
    * [Trino](Database-driver-Trino)
    * [Yellowbrick](Database-driver-Yellowbrick)
  * ### Cloud 
    * AWS 
      * [Athena](Database-driver-Amazon-Athena)
      * [DocumentDB](AWS-DocumentDB) ![](images/commercial.png)
      * [DynamoDB](AWS-DynamoDB) ![](images/commercial.png)
      * [Keyspaces](AWS-Keyspaces) ![](images/commercial.png)
      * [Neptune](Database-driver-Neptune) ![](images/commercial.png)
      * [Redshift](Database-driver-Amazon-Redshift)
      * [Timestream](Database-driver-Amazon-Timestream) ![](images/commercial.png)
    * Azure 
      * [CosmosDB](Database-driver-CosmosDB) ![](images/commercial.png)
      * [Cosmos DB for NoSQL](Database-driver-Azure-CosmosDB-for-NoSQL) ![](images/commercial.png)
      * [Databricks](Database-driver-Azure-Databricks)
    * Google 
      * [AlloyDB for PostgreSQL](Database-driver-AlloyDB-for-PostgreSQL) ![](images/commercial.png)
      * [BigQuery](Database-driver-BigQuery)
      * [Bigtable](Google-Bigtable) ![](images/commercial.png)
      * [Cloud SQL for MySQL](Database-driver-MySQL-on-Google-Cloud) ![](images/commercial.png)
      * [Cloud SQL for PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud) ![](images/commercial.png)
      * [Cloud SQL for SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud) ![](images/commercial.png)
      * [Firestore](Database-driver-Firestore) ![](images/commercial.png)
      * [Spanner](Database-driver-Google-Cloud-Spanner) ![](images/commercial.png)
    * [Snowflake](Snowflake)
      * [Snowflake authentication](Authentication-Snowflake)
  * ### Embedded 
    * [SQLite](Database-driver-SQLite)
  * ### File drivers 
    * [Multi Source](Database-driver-Files-MultiSource) ![](images/commercial.png)
    * [CSV](Database-driver-CSV)
    * [JSON](Database-driver-JSON) ![](images/commercial.png)
    * [Parquet](Database-driver-Parquet) ![](images/commercial.png)
    * [XLSX](Database-driver-XLSX) ![](images/commercial.png)
    * [XML](Database-driver-XML) ![](images/commercial.png)
* ## Database Navigator panel 
  * [Database Navigator overview](Database-Navigator)
  * [Simple and advanced View](Simple-and-Advanced-View)
  * [Configuring Filters](Configure-Filters)
  * [Filter Database objects](Filter-Database-Objects)
  * [Bookmarks](Bookmarks)
* ## Projects workspace 
  * [Projects overview](Projects)
  * [Projects View](Projects-View)
  * [Project Explorer](Project-Explorer)
  * [Project security](Project-security) ![](images/commercial.png)
* ## Editors in DBeaver 
  * [Editors overview](Database-Object-Editor)
  * ### Data Editor 
    * [Data Editor](Data-Editor)
    * #### Viewing and editing data 
      * [Data view and format](Data-View-and-Format)
      * [Data filters](Data-Filters)
      * [Data viewing and editing](Data-Viewing-and-Editing)
      * [Data refresh](Data-Refresh)
      * [Result set navigation](Navigation)
      * [Panels](Panels)
      * [Managing charts](Managing-Charts) ![](images/commercial.png)
      * [Mock data](Mock-Data-Generation-in-DBeaver) ![](images/commercial.png)
      * [Dashboards](Dashboards)
    * [Working with XML and JSON](Working-with-XML-and-JSON)
    * [Spatial geographic information system (GIS) data](Working-with-Spatial-GIS-data)
      * [GIS examples](GIS-examples)
    * #### Virtual entities 
      * [Virtual column expressions](Virtual-column-expressions)
      * [Virtual keys](Virtual-Keys)
    * #### Data Editor preferences 
      * [Data Editor preferences](Data-Editor-preferences)
      * [Data format preferences](Managing-Data-Formats)
  * ### SQL Editor tools 
    * [SQL Editor overview](SQL-Editor)
    * #### Query execution and management tools 
      * [SQL Execution](SQL-Execution)
      * [Query execution plan](Query-Execution-Plan)
      * [Script management](Script-Management)
    * #### Query development and assistance tools 
      * [SQL Assist and Auto Complete](SQL-Assist-and-Auto-Complete)
      * [SQL templates](SQL-Templates)
      * [Visual Query builder](Visual-Query-Builder) ![](images/commercial.png)
      * [SQL Formatting](SQL-Formatting)
      * [Variables panel](Variables-panel)
      * [Spelling](Spelling) ![](images/commercial.png)
    * [SQL Terminal](SQL-Terminal)
    * ##### AI Assistance 
      * [Overview](AI-Smart-Assistance)
      * [AI smart-completion](AI-smart-completion)
      * [AI chat](AI-chat) ![](images/commercial.png)
      * [AI speech recognition](AI-speech-recognition) ![](images/commercial.png)
      * [AI commands](AI-command)
      * [Query suggestion](AI-query-suggestion) ![](images/commercial.png)
      * [Explain query using AI](AI-query-explanation) ![](images/commercial.png)
      * [Smart metadata description](AI-smart-metadata-description) ![](images/commercial.png)
      * [Explain SQL errors](AI-error-explanation) ![](images/commercial.png)
      * [AI Assistance settings](AI-Assistance-settings)
      * [Disable AI assistance](Disable-AI-assistance)
    * [Client Side Commands](Client-Side-Scripting)
      * [Export Command](Export-Command)
  * ### Entity Relation Diagrams 
    * [Diagrams overview](ER-Diagrams)
    * [Database Structure Diagrams](Database-Structure-Diagrams)
    * [Custom Diagrams](Custom-Diagrams)
    * [Edit mode for Diagrams](Edit-mode) ![](images/commercial.png)
  * [Properties Editor](Properties-Editor)
  * [SQL Code Editor](SQL-Code-Editor)
  * [Dashboards](Dashboards)
  * ### Work with transactions in DBeaver 
    * [Transaction log](Transaction-Log)
    * [Pending Transactions](Pending-Transactions)
    * [Auto and manual commit modes](Auto-and-Manual-Commit-Modes)
  * [Query Manager](Query-Manager)
* ## Data import/export and operations 
  * [Data transfer](Data-transfer)
    * [Data import](Data-import)
      * [Data import and replace](Data-Import-and-Replace)
    * [Data export](Data-export)
      * [Data transfer external storage](Data-transfer-external-storage) ![](images/commercial.png)
    * [Data migration](Data-migration)
    * [Data transfer via email](Data-transfer-email) ![](images/commercial.png)
  * [Data compare](Data-compare) ![](images/commercial.png)
  * [Backup and restore](Backup-Restore)
* ## Schema compare 
  * [Schema compare overview](Schema-compare) ![](images/commercial.png)
  * [Using Liquibase in DBeaver](Using-Liquibase-in-DBeaver) ![](images/commercial.png)
* ## Search 
  * [Search overview](Search-Tool)
  * [Data Search](Data-Search)
  * [Database full text Search](DB-Full-Text-Search)
  * [Database metadata Search](DB-Metadata-Search)
  * [File Search](File-Search)
* ## Tasks 
  * [Task management](Task-Management)
  * [Task Scheduler](Task-Scheduler) ![](images/commercial.png)
  * [Composite Tasks](Composite-Tasks) ![](images/commercial.png)
* ## Integrated tools 
  * [GIT integration](Project-team-work) ![](images/commercial.png)
  * [Tableau integration](Tableau-integration-in-DBeaver) ![](images/commercial.png)
  * [Database debugger (PostgreSQL)](PGDebugger) ![](images/commercial.png)
  * [Optional extensions](Optional-extensions)
  * [Eclipse extensions](Eclipse-extensions)
  * [Extension office for Data Transfer](Extension-Office)
* ## DBeaver configuration 
  * ### User interface in DBeaver 
    * [Accessibility](Accessibility-Guide)
    * [User interface themes](User-Interface-Themes)
    * [UI language](UI-Language)
    * [Toolbar customization](Toolbar-Customization)
    * [Views](Views)
    * #### Workspace 
      * [Workspace location](Workspace-Location)
      * [Resetting your workspace](Reset-workspace)
  * [Keyboard shortcuts](Shortcuts)
  * [Importing CA certificates from your local Java into DBeaver](Importing-CA-certificates-from-your-local-Java-into-DBeaver)
  * [Configuration files](Configuration-files-in-DBeaver)
* ## DBeaver editions 
  * [Enterprise edition](Enterprise-Edition)
  * [Lite edition](Lite-Edition)
  * [Ultimate edition](Ultimate-Edition)
* ## Tutorials 
  * [New table creation](New-Table-Creation)
    * [Incorporating triggers](Incorporating-Triggers)
    * [Creating columns](Creating-columns)
    * [Creating Indexes](Creating-Indexes)
    * [Implementing constraints](Implementing-Constraints)
    * [Utilizing foreign keys](Utilizing-Foreign-Keys)
  * [How to create a sample database](Sample-Database)
  * [How to work with database Partitions](How-to-work-with-database-Partitions)
  * [How to import connections from external tools](How-to-import-Connections-from-External-Tools)
* ## Support and development 
  * ### Admin preferences in DBeaver 
    * [Admin manage preferences](Admin-Manage-Preferences)
    * [Admin manage connections](Admin-Manage-Connections)
    * [Admin manage drivers](Admin-Manage-Drivers)
    * [Admin preference restrictions](Admin-Preference-Restrictions)
    * [Admin variables](Admin-Variables)
    * [Pre-configured variables](Pre-configured-Variables)
  * ### [Command line](Command-Line)
  * ### [Session manager](Session-Manager-Guide)
  * ### Troubleshooting in DBeaver 
    * [Error Log](Log-files)
    * [Background Tasks](Background-Tasks)
    * [Troubleshooting system issues](Troubleshooting-system-issues)
    * [Making a thread dump](Making-a-thread-dump)
    * [Posting issues](Posting-issues)
    * [How to set a variable if dbeaver.ini is read only](How-to-set-a-variable-if-dbeaver-ini-is-read-only)
    * #### License administration 
      * [License administration overview](License-Administration) ![](images/commercial.png)
      * [How to import license](How-to-Import-License)
      * [How to reassign license](How-to-Reassign-License) ![](images/commercial.png)
      * [Differences between license types](Differences-between-license-types) ![](images/commercial.png)
  * [Windows Silent Install](Windows-Silent-Install)
  * [Snap Installation](Snap-installation)
  * [Statistics collection](Statistics-Collection)
  * [Release cycles](DBeaver-release-cycles) ![](images/commercial.png)
  * [Technical support information](Customer-technical-support-information) ![](images/commercial.png)
  * ### Developer tools <!--CMD:SKIP-->
    * [Debug options](Debug-options) <!--CMD:SKIP-->
    * [Build from sources](Build-from-sources) <!--CMD:SKIP-->
    * [How to manage DBeaver snap package](How-to-manage-DBeaver-snap-package) <!--CMD:SKIP-->
    * [Developing in Eclipse](Develop-in-Eclipse) <!--CMD:SKIP-->
    * [3rd party dependencies](3rd-party-dependencies) <!--CMD:SKIP-->
    * [Developing in IDEA](Develop-in-IDEA) <!--CMD:SKIP-->
    * [Contribute your code](Contribute-your-code) <!--CMD:SKIP-->
    * [Localization](Localization) <!--CMD:SKIP-->
      * [Brazilian Portuguese standardization proposals](Brazilian-Portuguese-Standardization-proposals) <!--CMD:SKIP-->
    * [Unit tests](Unit-Tests) <!--CMD:SKIP-->


# Contacts

For technical support, feature suggestions, and any other questions, please use our <a href="https://github.com/dbeaver/dbeaver/issues">GitHub Issue tracker</a>
