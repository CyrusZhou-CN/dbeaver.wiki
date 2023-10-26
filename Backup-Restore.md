**Note**: This feature is available in [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

<!-- START doctoc -->
#### Table of contents
- [Database Backup/restore](#database-backup/restore)
  - [Native client configuration](#native-client-configuration)
  - [Database dump object selector](#database-dump-object-selector)
  - [Database native tool configuration](#database-native-tool-configuration)
<!-- END doctoc -->

## Database Backup/restore

DBeaver supports native database backup/restore functions for the following databases:
- PostgreSQL
- MySQL
- MariaDB
- CockroachDB
- TiDB
- SingleStore
- EnterpriseDB
- Greenplum
- YugabyteDB
- CrateDB
- Materialize
- TimescaleDB
- Yellowbrick

The native backup restore differs from the standard DBeaver [data transfer](Data-Transfer) feature. It uses database native dump formats and it may work much faster as it uses special utilities for the direct high-performance database access.

These functions can be accessed from the Context Menu's Tools or the Main Menu's Database->Tools.
![](images/ug/tools/tools-menu.png)

### Native client configuration
In order to execute native backup/restore tools you need to configure the database native client. The native client is a set of binaries (different for different OSes) which will be executed by DBeaver to process an actual backup/restore.
The native client configuration can be done in [driver editor dialog](Database-drivers) or directly from the backup/restore wizard. Just click on the `Client ...` button in the button bar:
![](images/ug/tools/native-client-select.png)  

To configure a new client location, choose the `Browse ...` item and add a new client in the following dialog:  

![](images/ug/tools/native-client-manager.png)

### Database dump object selector
You can choose what schemas/tables you want to backup/dump:
![](images/ug/tools/dump-database-objects.png)

### Database native tool configuration
You can pass a set of additional dump/restore parameters to the native tool. The particular set of configuration options depends on the database type.  
![](images/ug/tools/dump-database-settings.png)