<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Export data](#export-data)
- [Import data](#import-data)
  - [Importing data from CSV file](#importing-data-from-csv-file)
  - [Importing data from Excel file](#importing-data-from-excel-file)
    - [Import parameters](#import-parameters)
    - [Additional features](#additional-features)
  - [Importing data from XML file](#importing-data-from-xml-file)
  - [Importing data from the database table](#importing-data-from-the-database-table)
  - [Patterns for data and time format](#patterns-for-data-and-time-format)
<!-- END doctoc -->


Data transfer is a crucial feature that enables you to export and import data in various formats as well as moving data between tables in the same or to different databases.

**Note:** The data transfer operation runs in the background, allowing you to continue working with your database during the export or import process. However, try to avoid changing data in the tables that have been selected for export or import until the process is complete.

## Export data

You can transfer data from one database to another or export it in different types and formats:
- `CSV`
- `XLSX` (Excel spreadsheet) <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>
- `HTML`
- `XML`
- `TXT`
- `JSON`
- `Markdown` files
- `SQL` statements
- Source code arrays

The process of exporting data follows a similar procedure for the supported formats. Therefore, in this guide, we will focus on the data exporting process using the `CSV` format.

1. Select the table or tables you want to export. In the context menu, choose **Export Data**.  
   **Note**: you can also export data from custom SQL query results. To do that, choose **Export data** in the results
   context menu.

   ![](images/dt/dt-export_menu.png)

2. In the window that appears, choose `CSV` and click **Next**.

   ![](images/dt/dt-export-format.png)

3. Set your data extraction options (how the data will be read from the tables). This may affect the extraction's
   performance.
   And set the export format option. They are specific to the data format you chose in step 2:

   ![](images/dt/dt-options-extract.png)

   | Setting name               | Description                                                                                                                                |
   |----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
   | **Maximum threads**        | Number of threads used for data extraction.                                                                                                |
   | **Extract type**           | Defines the method of data extraction (`Single query` or `Multiple queries`).                                                              |
   | **Segment size**           | The size of data segments to be extracted at a time (active while Multiple queries are selected as an **Extract type**).                   |
   | **Open new connection(s)** | Opens a new physical connection for data reading, recommended if you plan to continue working with the database during the export process. |
   | **Select row count**       | Queries row count before performing export to track progress, but may cause performance issues in some cases.                              |
   | **Fetch size**             | Number of rows the driver retrieves in one batch from the database.                                                                        |

   > **Tip:** The **Maximum threads** option is active when exporting data from multiple tables. It is recommended to set
   the number of threads to match the number of cores in your computer for optimal performance.
   
4. Configure the format settings.

   At this stage you configure the format settings for the output file. These settings determine how the data will
   be presented and encoded in the exported file.

   ![](images/dt/dt-format-settings.png)

   | Setting name             | Description                                                                                                                                                                                                                                                             |
   |--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   | **Formatting**           | Selects the formatting settings for the exported data. Reed more in the related [article](Managing-Data-Formats)                                                                                                                                                     |
   | **Binaries**             | Specifies how binary data is represented in the export.                                                                                                                                                                                                                 |
   | **Encoding**             | Sets the character encoding for the exported file.                                                                                                                                                                                                                      |
   | **Value display format** | Chooses the format for displaying values in the export.                                                                                                                                                                                                                 |
   | **Configure columns**    | Allows you to set which columns to export. Configure the columns to export by clicking **Configure**. In the **Action** column, use the down arrow on a row to toggle between **skip** or **export** for that column/table. <br> ![](images/dt/export-skip-columns.png) |

   > **Note**: The options within the Exporter settings section will vary and provide specific controls tailored to the
   > format selected for export.

5. Set options for output files or clipboards.

   ![](images/dt/dt-options-output.png)

> **Tip**: You can export files to a remote file system
> via [Cloud Storage](Cloud-Storage) using the **Browser remote file system**
> button ![](images/dt/Browser-remote-file-system-button.png). This feature is exclusively available to users of the
> Ultimate Edition, Team Edition, and CloudBeaver versions.

6. Review what you want to format and which format you will export. You can also save all your settings as a
   task in this step or change the task variables:

   ![](images/dt/dt-export-final.png)

7. Press finish. See extraction progress. You can keep working with your database during the export process as the
   extraction will be performed in the background.

   ![](images/dt/dt_message-success.png)

## Import data

You can import data to your database from `CSV`, `XLSX`, and `XML` files.

### Importing data from CSV file

1. Select one or more tables to which you want to import data. In the context menu, choose  **Import Data**:

   ![](images/dt/dt-import-menu.png)

2. In the window that appears, choose `CSV` and click **Next**.

   ![](images/dt/dt-import-format.png)

3. Select the input `CSV` file for each table you want to import. You can change the Importer settings (format specific) during this step:

   ![](images/dt/dt-import-files.png)

<!-- PRO versions: [UE, TE] start -->
> **Tip**: You can import files from a remote file system using the [Cloud Storage](Cloud-Storage) by
> clicking the **Browser remote file system** button ![](images/dt/Browser-remote-file-system-button.png). This feature is
> exclusively available to users of the Ultimate Edition, Team Edition, and CloudBeaver versions.
<!-- PRO versions: [UE, TE] end -->

4. Set mappings. Please refer to our [mapping process](Data-migration#step-3-tables-mapping) guide for more detailed information.

   ![](images/dt/dt-import-mappings.png)

5. Set options for loading data in the database. These options may affect the loading's performance:

   ![](images/dt/dt-options-load.png)

   Read our guide on [Data Import and Replace](Data-Import-and-Replace) to learn more about the replacing method option.

6. Review which file(s) and to which table(s) you will import. You can also save all your settings as a task in this
   step:

   ![](images/dt/dt-import-final.png)

7. Press finish. See extraction progress. You can keep working with your database during the export process as the data
   loading will be performed in the background.
   In the end, you will see the following status message:

   ![](images/dt/dt_message-success_import.png)  

### Importing data from Excel file
**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

1) Choose the database table (or tables) you want to import data into. Do this by right-clicking on the table name in
   the **Database Navigator** section and then clicking on **Import Data**.

   ![](images/dt/xlsx/dt-xlsx-import-files.png)

2) In the window that appears, choose `XLSX` and click **Next**.

   ![](images/dt/xlsx/dt-xlsx-import-source.png)

3) In the following window, choose the file that contains the data you wish to import into the table. Select the
   appropriate settings described in the [section](#import-parameters) below, then click **Next**.

   ![](images/dt/xlsx/dt-xlsx-input-files.png)

<!-- PRO versions: [UE, TE] start -->
> **Tip**: You can import files from a remote file system using the [Cloud Storage](Cloud-Storage) by
> clicking the **Browser remote file system** button ![](images/dt/Browser-remote-file-system-button.png). This feature is
> exclusively available to users of the Ultimate Edition, Team Edition, and CloudBeaver versions.
<!-- PRO versions: [UE, TE] end -->


4) In the next window, set XLSX-to-table mappings. Please refer to our [mapping process](Data-migration#step-3-tables-mapping) guide for more detailed information.

   ![](images/dt/xlsx/dt-xlsx-tables-mapping.png)

5) Select your data load settings in the subsequent window, and then click **Next**. For more information, please refer to our article's section [**Data load settings**](Data-migration#step-5-data-load-settings) article.

   ![](images/dt/xlsx/dt-xlsx-data-load-settings.png)

6) In the final window, you can review all the settings you selected earlier. If you missed something, you could go **Back**
   and fix it. When you are ready, finish the import by clicking **Proceed**.

   ![](images/dt/xlsx/dt-xlsx-confirm.png)

7) If the `XLSX` file is valid and there are no errors, you will see a notification window with information about the
   completion of the task. You can keep working with your database during export, as the data
   loading will be performed in the background.

   ![](images/dt/xml/dt-xml-complete.png)

#### Import parameters

|  Setting name             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Header position**       | Determines the location of the column names in the Excel table, either at the top or none. This setting specifies whether the column names are located in the first row of the Excel table or if there are no column names present.                                                                                                                                                                                                                                 |
| **Skip empty rows**       | If this setting is enabled, any open string values encountered during the data processing will be ignored and not inserted into the corresponding cells in the row. If the setting is disabled, all cells in the row will be filled with a `NULL` value if an empty string is encountered.                                                                                                                                                                          |
| **Import all sheets**     | Specifies that all sheets in the file should be imported during the data import process.                                                                                                                                                                                                                                                                                                                                                                            |
| **Specific sheet name**   | Enables you to choose a particular sheet from the Excel file for importing during the data transfer process.                                                                                                                                                                                                                                                                                                                                                        |
| **Date/time format**      | Use this setting to specify the date format used in the `XLSX` file. This is used to clarify the date format during the import process and does not affect the output data. You can refer to the section [Patterns for data import](#patterns-for-data-and-time-format) for details on the format pattern syntax.                                                                                                                                                   |
| **Timezone ID**           | The local machine timezone is used by default. There are three ways to specify the timezone: <br> 1) Local zone offset: Specify the offset from UTC in the format of either a positive or negative number (e.g., +3, -04:30). <br> 2) Specific zone offset: Specify the offset from GMT or UTC in the format of GMT+/-X or UTC+/-X (e.g., GMT+2, UTC+01:00). <br> 3) Region-based: Specify the timezone using a region-based identifier such as UTC, ECT, PST, etc. |
| **Sample rows count**     | Determines the number of rows that will be used as a sample to estimate the length and data types of the imported data.                                                                                                                                                                                                                                                                                                                                             |
| **Minimum column length** | This value is used when creating a new column and, if necessary, specifying its type. It indicates the minimum number of characters or digits expected in the column. This information helps determine the appropriate data type and size for the column during the creation process.                                                                                                                                                                               |
| **Save task**             | Opens the [**Save Task window**](Task-Management) to assist in creating a task during the data transfer process. This window provides options and settings for creating and configuring a task related to the data transfer operation.                                                                                                                                                                                                                           |

#### Additional features

When importing from Excel files, DBeaver provides additional features to enhance your data transfer experience:

- **Allow importing multiple sheets into different tables**: DBeaver allows you to import multiple sheets from a single
  `XLSX` file into different tables in your database.

### Importing data from XML file

1) Select the database table (or tables) where you want to import data. Do this by right-clicking on the table name in
   the **Database Navigator** section, then clicking on **Import Data**.

   ![](images/dt/xlsx/dt-xlsx-import-files.png)

2) In the window that appears, select `XML` and then click **Next**.

   ![](images/dt/xml/dt-xml-import-source.png)

3) In the following window, select the `XML` file that contains the data you want to import, then click **Next**.

   ![](images/dt/xml/dt-xml-input-file.png)

<!-- PRO versions: [UE, TE] start -->
> **Tip**: You can import files from a remote file system using the [Cloud Storage](Cloud-Storage) by
> clicking the **Browser remote file system** button ![](images/dt/Browser-remote-file-system-button.png). This feature is
> exclusively available to users of the Ultimate Edition, Team Edition, and CloudBeaver versions.
<!-- PRO versions: [UE, TE] end -->

4) In the next window set XLSX-to-table mappings. Please refer to our guide for detailed information on the [mapping process](Data-migration#step-3-tables-mapping).

   ![](images/dt/xml/dt-xml-table-mapping.png)

5) select your data load settings in the subsequent window, and then click **Next**. For more information, please refer to our article's section [**Data load settings**](Data-migration#data-load-settings).

   ![](images/dt/xml/dt-xml-data-load-settings.png)

6) In the final window, you can review all the settings you selected earlier. If you missed something, you can go back
   and adjust it. Once you are happy with everything, finish the import by clicking **Proceed**.

   ![](images/dt/xml/dt-xml-confirm.png)

7) If the file is valid and there are no errors, you will see a notification window with information about the completion
   of the task. You can keep working with your database during export, as the data
   loading will be performed in the background.

   ![](images/dt/xml/dt-xml-complete.png)

### Importing data from the database table

DBeaver offers seamless data migration capabilities, allowing you to transfer data from one database table to another.
For more detailed instructions and insights on data migration, you can refer to our [Data Migration](Data-migration) guide.

### Patterns for data and time format

When specifying the date/time format for data import, ensure that you use the correct format specifiers. A common issue
involves confusing format codes, such as using `MM` (for months) when `mm` (for minutes) is intended.

Refer to the table below for a list of common format symbols and their meanings.

| Symbol | Meaning                    | Presentation | Examples                                       |
|--------|----------------------------|--------------|------------------------------------------------|
| `G`    | era                        | text         | AD; Anno Domini; A                             |
| `u`    | year                       | year         | 2004; 04                                       |
| `y`    | year-of-era                | year         | 2004; 04                                       |
| `D`    | day-of-year                | number       | 189                                            |
| `M/L`  | month-of-year              | number/text  | 7; 07; Jul; July; J                            |
| `d`    | day-of-month               | number       | 10                                             |
| `Q/q`  | quarter-of-year            | number/text  | 3; 03; Q3; 3rd quarter                         |
| `Y`    | week-based-year            | year         | 1996; 96                                       |
| `w`    | week-of-week-based-year    | number       | 27                                             |
| `W`    | week-of-month              | number       | 4                                              |
| `E`    | day-of-week                | text         | Tue; Tuesday; T                                |
| `e/c`  | localized day-of-week      | number/text  | 2; 02; Tue; Tuesday; T                         |
| `F`    | week-of-month              | number       | 3                                              |
| `a`    | am-pm-of-day               | text         | PM                                             |
| `h`    | clock-hour-of-am-pm (1-12) | number       | 12                                             |
| `K`    | hour-of-am-pm (0-11)       | number       | 0                                              |
| `k`    | clock-hour-of-am-pm (1-24) | number       | 0                                              |
| `H`    | hour-of-day (0-23)         | number       | 0                                              |
| `m`    | minute-of-hour             | number       | 30                                             |
| `s`    | second-of-minute           | number       | 55                                             |
| `S`    | fraction-of-second         | fraction     | 978                                            |
| `A`    | milli-of-day               | number       | 1234                                           |
| `n`    | nano-of-second             | number       | 987654321                                      |
| `N`    | nano-of-day                | number       | 1234000000                                     |
| `V`    | time-zone ID               | zone-id      | America/Los_Angeles; Z; -08:30                 |
| `z`    | time-zone name             | zone-name    | Pacific Standard Time; PST                     |
| `O`    | localized zone-offset      | offset-O     | GMT+8; GMT+08:00; UTC-08:00;                   |
| `X`    | zone-offset 'Z' for zero   | offset-X     | Z; -08; -0830; -08:30; -083015; -08:30:15;     |
| `x`    | zone-offset                | offset-x     | +0000; -08; -0830; -08:30; -083015; -08:30:15; |
| `Z`    | zone-offset                | offset-Z     | +0000; -0800; -08:00;                          |

> For more information on valid patterns, see
> the [Java DateTimeFormatter Patterns](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#patterns).