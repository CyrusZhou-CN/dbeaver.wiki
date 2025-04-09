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
  * [Local client configuration](Local-Client-Configuration)
  * [Connection types](Connection-Types)
  * [Multiple datasource connections](Separate-Connections)
  * [Configure connection initialization settings](Configure-Connection-Initialization-Settings)
  * ### Network configuration settings 
    * [SSH configuration](SSH-Configuration)
    * [SSL configuration](SSL-Configuration)
    * [Proxy configuration](Proxy-configuration)
    * [Kubernetes configuration](Kubernetes-configuration) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [AWS SSM configuration](AWS-SSM-Configuration) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * #### System operations and security 
      * [Shell commands](Working-with-Shell-Commands-in-DBeaver)
      * [Changing current user password](Change-current-user-password)
  * ### Database authentication models 
    * [Authentication models overview](Database-authentication-models)
    * [Database native](Authentication-Database-Native)
    * [DBeaver profile](Authentication-DBeaver-profile) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Kerberos authentication](Kerberos-Authentication) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Microsoft Entra ID](Authentication-Microsoft-Entra-ID) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Authentication MongoDB](Authentication-MongoDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [PostgreSQL Pgpass](Authentication-PostgreSQL-Pgpass)
    * [PostgreSQL SSPI (Windows SSO)](Authentication-PostgreSQL-SSPI) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Oracle authentication models](Connecting-to-Oracle-databases)
    * [Authentication Salesforce](Authentication-Salesforce) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Mysql two-factor authentication](Authentication-MySQL-Two-factor) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * ### Cloud databases configuration 
    * #### Cloud Explorer tools 
      * [Cloud Explorer overview](Cloud-Explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [AWS Cloud Explorer](AWS-Cloud-Explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Azure Cloud Explorer](Azure-Cloud-Explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Google Cloud Explorer](Google-Cloud-Explorer) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Cloud Storage](Cloud-Storage) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * #### Cloud settings in DBeaver 
      * [Managing AWS permissions](AWS-Permissions) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Azure Permissions](Azure-Permissions) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Working with AWS SSO](AWS-SSO) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Working with Google Cloud Explorer SSO](GCP-SSO) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [AWS credentials](AWS-Credentials) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Google Cloud Explorer credentials](GCP-Credentials) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * ### Driver settings 
    * [Database drivers](Database-drivers)
    * [File-based driver properties](File-based-driver-properties) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [How to add additional artifacts to the driver](How-to-add-additional-artifacts-to-the-driver)
    * [ODBC JDBC driver](ODBC-JDBC-Driver) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Deprecated legacy ODBC driver](Deprecated-legacy-ODBC-driver)
    * [JDBC time zones](JDBC-Time-Zones)
    * [JDBC tracing](JDBC-Tracing)
  * ### Security in DBeaver 
    * [Security in DBeaver PRO](Security-in-DBeaver-PRO) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * #### Password secure storage 
      * [Password secure storage overview](Security)
      * [Master password](Managing-Master-Password) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Automation (console) security](Automation-Security) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Integrated security](Integrated-Security)
    * [Secret Providers](Secret-Providers) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>

* ## Databases support
  * ### Classic 
    * [Apache Hive](Apache-Hive)
    * [Cassandra](Cassandra) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [ClickHouse](Clickhouse)
    * [Couchbase](Couchbase) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Database driver IBM Db2](Database-driver-IBM-Db2)
    * [Greenplum](Database-driver-Greenplum)
    * [InfluxDB](InfluxDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server)
    * [MongoDB](MongoDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [MongoDB authentication](Authentication-MongoDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [MySQL](Database-driver-MySQL)
      * [Mysql two-factor authentication](Authentication-MySQL-Two-factor) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Netezza](Database-driver-Netezza)
    * [Oracle](Oracle)
      * [Oracle authentication models](Connecting-to-Oracle-databases)
      * [Oracle SQL Plus script execution](SQL-Plus-Script-Execution)
    * [PostgreSQL](Database-driver-PostgreSQL)
      * [Arrays](PostgreSQL-Arrays)
      * [Extensions](PostgreSQL-Extensions)
      * [Pgpass authentication](Authentication-PostgreSQL-Pgpass)
      * [SSPI authentication (Windows SSO)](Authentication-PostgreSQL-SSPI) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Redis](Redis) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Salesforce](Database-driver-Salesforce) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Salesforce authentication](Authentication-Salesforce) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Teradata](Database-driver-Teradata)
  * ### Cloud 
    * AWS 
      * [Athena](Database-driver-Amazon-Athena)
      * [DocumentDB](AWS-DocumentDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [DynamoDB](AWS-DynamoDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Keyspaces](AWS-Keyspaces) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Neptune](Database-driver-Neptune) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Redshift](Database-driver-Amazon-Redshift)
      * [Timestream](Database-driver-Amazon-Timestream) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * Azure 
      * [CosmosDB](Database-driver-CosmosDB) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Databricks](Database-driver-Azure-Databricks)
    * Google 
      * [AlloyDB for PostgreSQL](Database-driver-AlloyDB-for-PostgreSQL) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [BigQuery](Database-driver-BigQuery)
      * [Bigtable](Google-Bigtable) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Cloud SQL for MySQL](Database-driver-MySQL-on-Google-Cloud) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Cloud SQL for PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Cloud SQL for SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Firestore](Database-driver-Firestore) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Spanner](Database-driver-Google-Cloud-Spanner) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Snowflake](Snowflake)
      * [Snowflake authentication](Authentication-Snowflake)
  * ### Embedded 
    * [SQLite](Database-driver-SQLite)
  * ### File drivers 
    * [Multi Source](Database-driver-Files-MultiSource) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [CSV](Database-driver-CSV)
    * [JSON](Database-driver-JSON) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Parquet](Database-driver-Parquet) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [XLSX](Database-driver-XLSX) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [XML](Database-driver-XML) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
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
  * [Project security](Project-security) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* ## Editors in DBeaver 
  * [Editors overview](Database-Object-Editor)
  * ### Data Editor tools 
    * [Data Editor overview](Data-Editor)
    * #### Viewing and editing data 
      * [Data View and Format](Data-View-and-Format)
      * [Data Filters](Data-Filters)
      * [Data viewing and editing](Data-Viewing-and-Editing)
      * [Data refresh](Data-Refresh)
      * [Navigation](Navigation)
    * #### Data operations 
      * [Managing Panels](Panels)
      * [Managing Data formats](Managing-Data-Formats)
      * [Managing Charts](Managing-Charts) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * #### Advanced data types 
      * [Working with Spatial Geographic Information System (GIS) data](Working-with-Spatial-GIS-data)
        * [GIS examples](GIS-examples)
      * [Working with XML and JSON](Working-with-XML-and-JSON)
      * [Virtual column expressions](Virtual-column-expressions)
      * [Virtual keys](Virtual-Keys)
    * [Mock Data generation](Mock-Data-Generation-in-DBeaver) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * ### SQL Editor tools 
    * [SQL Editor overview](SQL-Editor)
    * #### Query execution and management tools 
      * [SQL Execution](SQL-Execution)
      * [Query execution plan](Query-Execution-Plan)
      * [Script management](Script-Management)
    * #### Query development and assistance tools 
      * [SQL Assist and Auto Complete](SQL-Assist-and-Auto-Complete)
      * [SQL templates](SQL-Templates)
      * [Visual Query builder](Visual-Query-Builder) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [SQL Formatting](SQL-Formatting)
      * [Variables panel](Variables-panel)
      * [Spelling](Spelling) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [SQL Terminal](SQL-Terminal)
    * ##### AI Assistance 
      * [AI Smart Assistance](AI-Smart-Assistance)
      * [AI Smart-completion](AI-smart-completion)
      * [AI Chat](AI-chat) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [AI Commands](AI-command) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [AI Assistance settings](AI-Assistance-settings)
      * [Disable AI assistance](Disable-AI-assistance)
    * [Client Side Commands](Client-Side-Scripting)
      * [Export Command](Export-Command)
  * ### Entity Relation Diagrams 
    * [Diagrams overview](ER-Diagrams)
    * [Database Structure Diagrams](Database-Structure-Diagrams)
    * [Custom Diagrams](Custom-Diagrams)
    * [Edit mode for Diagrams](Edit-mode) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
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
      * [Data transfer external storage](Data-transfer-external-storage) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
    * [Data migration](Data-migration)
    * [Data transfer via email](Data-transfer-email) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Data compare](Data-compare) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Backup and restore](Backup-Restore)
* ## Schema compare 
  * [Schema compare overview](Schema-compare) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Using Liquibase in DBeaver](Using-Liquibase-in-DBeaver) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* ## Search 
  * [Search overview](Search)
  * [Data Search](Data-Search)
  * [Database full text Search](DB-Full-Text-Search)
  * [Database metadata Search](DB-Metadata-Search)
  * [File Search](File-Search)
* ## Tasks 
  * [Task management](Task-Management)
  * [Task Scheduler](Task-Scheduler) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Composite Tasks](Composite-Tasks) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
* ## Integrated tools 
  * [GIT integration](Project-team-work) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Tableau integration](Tableau-integration-in-DBeaver) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Database debugger (PostgreSQL)](PGDebugger) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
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
  * [Certificate management](Managing-Truststore-Settings) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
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
      * [License administration overview](License-Administration) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [How to import license](How-to-Import-License)
      * [How to reassign license](How-to-Reassign-License) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
      * [Differences between license types](Differences-between-license-types) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Windows Silent Install](Windows-Silent-Install)
  * [Snap Installation](Snap-installation)
  * [Statistics collection](Statistics-Collection)
  * [Release cycles](DBeaver-release-cycles) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
  * [Technical support information](Customer-technical-support-information) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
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
