<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- DOCTOC SKIP -->
#### DBeaver Desktop Documentation

#### General User Guide
- [Getting started](Getting-started)
  - [Installation](Installation)
  - [How to import license](How-to-Import-License)
  - [Application window overview](Application-Window-Overview)
  - [Basic operations in DBeaver](Basic-operations-with-DBeaver)

- Views
  - [Database Navigator](Database-Navigator)
    - [Filter Database Objects](Filter-Database-Objects)
    - [Configure Filters](Configure-Filters)
    - [Simple and Advanced View](Simple-and-Advanced-View)
  - [Projects View](Projects-View)
  - [Project Explorer](Project-Explorer)
  - [Query Manager](Query-Manager)
  - [Background Tasks](Background-Tasks)
- [Database Object Editor](Database-Object-Editor)
  - [Data Editor](Data-Editor)
    - [Navigation](Navigation)
    - [Data View and Format](Data-View-and-Format)
    - [Data Filters](Data-Filters)
    - [Data Refresh](Data-Refresh)
    - [Data Viewing and Editing](Data-Viewing-and-Editing)
    - [Panels](Panels)
    - [Managing Charts](Managing-Charts) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Data Search](Data-Search)
    - [Data transfer](Data-transfer)
    - [SQL Generation](SQL-Generation)
    - [Working with spatial/GIS data](Working-with-Spatial-GIS-data)
    - [Working with XML and JSON](Working-with-XML-and-JSON)
    - [Managing Data Formats](Managing-Data-Formats)
    - [Virtual column expressions](Virtual-column-expressions)
  - [Properties Editor](Properties-Editor)
  - [ER Diagrams](ER-Diagrams)
    - [Database Structure Diagrams](Database-Structure-Diagrams)
    - [Custom Diagrams](Custom-Diagrams)
    - [Edit mode](Edit-mode) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- [SQL Editor](SQL-Editor)
  - [Toolbar Customization](Toolbar-Customization)
  - [SQL Templates](SQL-Templates)
  - [SQL Assist and Auto-Complete](SQL-Assist-and-Auto-Complete)
  - [AI Smart Assistance (ChatGPT)](AI-Smart-Assistance)
  - [SQL Formatting](SQL-Formatting)
  - [SQL Execution](SQL-Execution)
  - [SQL Terminal](SQL-Terminal)
  - [Variables panel](Variables-panel)
  - [Query Execution Plan](Query-Execution-Plan)
  - [Visual Query Builder](Visual-Query-Builder) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Script Management](Script-Management)
  - Client Side Commands
    - [Export Command](Export-Command)
  - Debug
    - [PostgreSQL Debugger](PGDebugger) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- Search
  - [File Search](File-Search)
  - [DB Full-Text Search](DB-Full-Text-Search)
  - [DB Metadata Search](DB-Metadata-Search)
- Data management
  - [Schema compare](Schema-compare) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Data compare](Data-compare) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [MockData generation](Mock-Data-Generation-in-DBeaver) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Using Liquibase in DBeaver](Using-Liquibase-in-DBeaver) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- Usability enhancements
  - [Spelling](Spelling) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Dashboards, DB monitoring](Dashboards)
  - [Shortcuts](Shortcuts)
  - [Accessibility](Accessibility-Guide)
  - [Bookmarks](Bookmarks)
- Security
  - [Managing Master password](Managing-Master-Password) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Security in PRO products](Security-in-DBeaver-PRO) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- Projects
  - [Project security](Project-security) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Team work (Git)](Project-team-work)

#### Database Management
- [Sample Database](Sample-Database)
- [Database Connections](Create-Connection)
  - [Edit Connection](Edit-Connection)
  - [Invalidate/Reconnect to Database](Invalidate-and-Reconnect-to-Database)
  - [Disconnect from Database](Disconnect-from-Database)
  - [Change current user password](Change-current-user-password)
  - Advanced settings
    - [SSH Configuration](SSH-Configuration)
    - [Proxy configuration](Proxy-configuration)
    - [Kubernetes configuration](Kubernetes-configuration) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Kerberos authentication](Kerberos-Authentication) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [AWS SSM configuration](AWS-SSM-Configuration) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Certificate Management](Managing-Truststore-Settings) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Separate Connections](Separate-Connections) <!--CMD:SKIP-->
  - Cloud configuration settings
    - [AWS Credentials](AWS-Credentials) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [AWS SSO](AWS-SSO) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [AWS Permissions](AWS-Permissions) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [GCP Credentials](GCP-Credentials) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [GCP SSO](GCP-SSO) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- [Local Client Configuration](Local-Client-Configuration)
- [Connection Types](Connection-Types)
- [Configure Connection Initialization Settings](Configure-Connection-Initialization-Settings)
- [Tableau integration](Tableau-integration-in-DBeaver) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- Transactions
  - [Auto and Manual Commit Modes](Auto-and-Manual-Commit-Modes)
  - [Transaction Log](Transaction-Log)
  - [Pending transactions](Pending-Transactions)
- Drivers
  - [Database drivers](Database-drivers)
  - [JDBC-ODBC bridge](ODBC-JDBC-Driver) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- Tasks
  - [Data export/import](Data-transfer)
  - [Data migration](Data-migration)
  - [Data Import and Replace](Data-Import-and-Replace)
  - [Database backup/restore](Backup-Restore) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Task management](Task-Management)
  - [Task scheduler](Task-Scheduler) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Composite tasks](Composite-Tasks) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Sending results by e-mail](Data-transfer-email) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Uploading result to external storage](Data-transfer-external-storage) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- [Cloud Explorer](Cloud-Explorer) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [AWS](AWS-Cloud-Explorer) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Azure](Azure-Cloud-Explorer) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Google](Google-Cloud-Explorer) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- [Cloud Storage](Cloud-Storage) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>

#### DBeaver PRO
- [Enterprise Edition](Enterprise-Edition)
- [Lite Edition](Lite-Edition) <!--CMD:SKIP-->
- [Ultimate Edition](Ultimate-Edition) <!--CMD:SKIP-->
- [Team Edition](https://dbeaver.com/dbeaver-team-edition/) <!--CMD:SKIP-->
   - [Migrating to Team Edition from single-user products](Team-Edition-Migration) <!--CMD:SKIP--> <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>

#### Databases support
- Classic
  - [Apache Hive/Spark/Impala](Apache-Hive)
  - [Cassandra](Cassandra) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [ClickHouse](Clickhouse)
  - [Couchbase](Couchbase) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Greenplum](Database-driver-Greenplum)
  - [IBM Db2](Database-driver-IBM-Db2)
  - [InfluxDB](InfluxDB) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [MariaDB](Database-driver-MariaDB)
  - [Microsoft SQL Server](Database-driver-Microsoft-SQL-Server)
  - [MongoDB](MongoDB) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [MySQL](Database-driver-MySQL)
  - [Netezza](Database-driver-Netezza)
  - [Oracle](Oracle)
  - [PostgreSQL](Database-driver-PostgreSQL)
  - [Redis](Redis) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Salesforce](Database-driver-Salesforce) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [SQLite](Database-driver-SQLite)
  - [Teradata](Database-driver-Teradata)
- Cloud
  - AWS
    - [Athena](Database-driver-Amazon-Athena)
    - [DocumentDB](AWS-DocumentDB) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [DynamoDB](AWS-DynamoDB) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Keyspaces](AWS-Keyspaces) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Redshift](Database-driver-Amazon-Redshift)
    - [Timestream](Database-driver-Amazon-Timestream) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - Azure
    - [CosmosDB](Database-driver-CosmosDB) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Databricks](Database-driver-Azure-Databricks)
  - Google
    - [AlloyDB for PostgreSQL](Database-driver-AlloyDB-for-PostgreSQL) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [BigQuery](Database-driver-BigQuery) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Bigtable](Google-Bigtable) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Cloud SQL for MySQL](Database-driver-MySQL-on-Google-Cloud) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Cloud SQL for PostgreSQL](Database-driver-PostgreSQL-on-Google-Cloud) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Cloud SQL for SQL Server](Database-driver-Microsoft-SQL-Server-on-Google-Cloud) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Firestore](Database-driver-Firestore) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
    - [Spanner](Database-driver-Google-Cloud-Spanner) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
  - [Snowflake](Snowflake)

#### Customizing DBeaver
- [Changing interface language](UI-Language)
- [DBeaver extensions - Office, Debugger, SVG](Optional-extensions) <!--CMD:SKIP-->
- [Installing extensions - Themes, version control, etc](Eclipse-extensions)
- [User Interface Themes](User-Interface-Themes)

#### Troubleshooting
- [Command Line](Command-Line)
- [Reset UI settings](Reset-UI-settings)
- [Reset workspace](Reset-workspace)
- [Troubleshooting system issues](Troubleshooting-system-issues)
- [Posting issues](Posting-issues)
- [Log files](Log-files)
- [JDBC trace](JDBC-Tracing)
- [Thread dump](Making-a-thread-dump)

#### Admin Guide
- [Managing connections](Admin-Manage-Connections)
- [Managing variables](Admin-Variables)
- [Managing drivers](Admin-Manage-Drivers)
- [Managing preferences](Admin-Manage-Preferences)
- [Managing restrictions](Admin-Preference-Restrictions)
- [Windows Silent Install](Windows-Silent-Install)
- [Snap installation](Snap-installation) <!--CMD:SKIP-->

#### License management
- [License Administration](License-Administration) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>
- [How to Import License](How-to-Import-License)
- [How to Reassign License](How-to-Reassign-License) <img src="dbeaver/images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;"/>

#### Tutorials
- [Connecting to Oracle Database using JDBC OCI driver](Connecting-to-Oracle-Database-using-JDBC-OCI-driver)
- [Importing CA certificates from your local Java into DBeaver](Importing-CA-certificates-from-your-local-Java-into-DBeaver)
- [SSL configuration](SSL-Configuration)
- [How to set a variable if dbeaver.ini is read-only](How-to-set-a-variable-if-dbeaver.ini-is-read-only)
- [New Table Creation](New-Table-Creation)
  - [Creating columns](Creating-columns)
  - [Implementing Constraints](Implementing-Constraints)
  - [Utilizing Foreign-Keys](Utilizing-Foreign-Keys)
  - [Creating Indexes](Creating-Indexes)
  - [Incorporating Triggers](Incorporating-Triggers)

#### Development  <!--CMD:SKIP-->
- [Build from sources](Build-from-sources) <!--CMD:SKIP-->
- [Develop in Eclipse](Develop-in-Eclipse) <!--CMD:SKIP-->
- [Develop in IDEA](Develop-in-IDEA) <!--CMD:SKIP-->
- [Develop in VS Code](https://github.com/dbeaver/dbeaver-workspace-vscode) <!--CMD:SKIP-->
- [Resources localization](Localization) <!--CMD:SKIP-->
- [Unit Tests](Unit-Tests) <!--CMD:SKIP-->
- [Code contribution](Contribute-your-code) <!--CMD:SKIP-->