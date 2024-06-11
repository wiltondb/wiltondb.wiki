**On this page:**

 - [Prerequisites](#prerequisites)
 - [GUI Data Transfer tool overview](#gui-data-transfer-tool-overview)
 - [Export data from MSSQL](#export-data-from-mssql)
 - [Use Windows Authentication with MSSQL](#use-windows-authentication-with-mssql)
 - [Import data into WiltonDB](#import-data-into-wiltondb)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)
 4. [Schema import with SSMS](Schema-import-with-SSMS)
 5. [Data import with bcp](Data-import-with-bcp)

GUI Data Transfer tool overview
-------------------------------

[bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16) is a robust tool, but, being a CLI tool with numerous flags, it may be cumbersome to use outside of scripting.

[WiltonDB Data Transfer tool](https://github.com/wiltondb/wdb_transfer) is a user-friendly GUI wrapper for `bcp`. It does not intend to be a comprehensive wrapper, its primary usage is to transfer data from MSSQL to WiltonDB. It effectively covers one narrow use case of `bcp` functionality, when all records from specified tables are exported in binary (native) format and can be imported into destination tables with the same name.

Data Transfer tool requires [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) to be installed (direct download link: [VC_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)).

**Note: this GUI tool requires `bcp` utility (and the ODBC Driver `bcp` depends on) to be installed and added to PATH system environment variable.**

Export data from MSSQL
----------------------

In this example we will use [AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) sample database that is restored into MSSQL running locally on port `6433`.

Install `bcp` utility (and the correct version of ODBC driver for it), download the [latest version](https://github.com/wiltondb/wdb_transfer/releases) of `wdb_transfer.exe`, run it, enter MSSQL connection parameters and press "Load DB names" button:

![01](https://github.com/wiltondb/wiltondb/assets/9497509/cd30dad1-99d0-46dd-9c2a-2d8ddba1cd3c)

After database names are loaded, choose "AdventureWorks2019" in a drop-down list, table names and estimated number of rows in them will be displayed:

![02](https://github.com/wiltondb/wiltondb/assets/9497509/cc94a1b5-1f34-4b7d-aaef-ebb1bbbdb805)

We are choosing `Sales.SalesOrderDetail` and `Production.WorkOrder` tables that contain `121317` and `72591` rows. Double click corresponding rows to change the "Export" column to `YES`, choose destination directory and press "Run data export" button:

![03](https://github.com/wiltondb/wiltondb/assets/9497509/b0bb1a43-ea2e-4acb-b895-cedd6cf30392)
![04](https://github.com/wiltondb/wiltondb/assets/9497509/251e45fb-d946-4a7e-9083-34d880b1399b)

Export file is a ZIP archive that contains compressed binary records and a [format file](https://github.com/wiltondb/wiltondb/wiki/Data-import-with-bcp#create-format-file) for each exported table:

![05](https://github.com/wiltondb/wiltondb/assets/9497509/06d0ff1d-e94c-41ee-956f-9c51ff8e14da)

Note: the number of rows displayed for each table is an **estimated** number obtained from DB system catalogs. Getting actual number of rows from many tables is a relatively expensive operation. This **estimated number may be wildly different from the actual number**. When export is done from WiltonDB, the following [PostgreSQL-specific notes](https://wiki.postgresql.org/wiki/Count_estimate) are applicable. 

Use Windows Authentication with MSSQL
-------------------------------------

[Windows Authentication](https://learn.microsoft.com/en-us/sql/relational-databases/security/choose-an-authentication-mode?view=sql-server-ver16#connecting-through-windows-authentication) can be used instead of login/password one when performing export from MSSQL. To use it enable "Use Windows Authentication" checkbox and specify the MSSQL instance name to connect to:

![01](https://github.com/wiltondb/wiltondb/assets/9497509/b1de0f3b-a1a9-4ff1-b958-147e5338039e)

Note, that for Windows Authentication to work it may be necessary to specify the "hostname" not as an IP address, but as a Windows machine name. Otherwise connection check and database names load may pass, but `bcp.exe` invocation may fail with "Cannot generate SSPI context" error.

Also, when Windows Authentication is enabled, [SQL Server Browser service](https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-browser-service?view=sql-server-ver16) is used to fetch the actual TCP port to connect to specified MSSQL instance. Make sure that **SQL Server Browser service is enabled**.

[-T flag](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16#-t) is used when `bcp.exe` is run with Windows Authentication enabled.

Windows Authentication is **NOT supported with WiltonDB**.

Import data into WiltonDB
-------------------------

In this example we use WiltonDB running locally on port `1433` with `AdventureWorks2019` DB schema already imported (see [Schema import with SSMS](Schema-import-with-SSMS) for details).

Choose "File" -> "DB Connection" to open connection dialog, enter connection parameters and press "Load DB names" button:

![06](https://github.com/wiltondb/wiltondb/assets/9497509/bd8b64f5-3256-4cc5-9979-4049d66bad0d)

When DB names are loaded, open "Import" tab and choose the exported file and the destination DB `adventureworks2019`:

![07](https://github.com/wiltondb/wiltondb/assets/9497509/87ee21bd-2afd-4f24-87b0-11b722d4434c)

Double click the tables to change "Import" column to `YES` and press "Run data import" button:

![08](https://github.com/wiltondb/wiltondb/assets/9497509/65d7f44c-de21-434d-8a45-26db56ee4b73)

After import is complete we can browse imported data in SSMS:

![09](https://github.com/wiltondb/wiltondb/assets/9497509/4ed1db1b-5bf1-4a9f-843e-70c57fb843fb)

