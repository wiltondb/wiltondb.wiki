**On this page:**

 - [Prerequisites](#prerequisites)
 - [GUI Data Transfer tool overview](#gui-data-transfer-tool-overview)
 - [Export data from MSSQL](#export-data-from-mssql)
 - [Connect to MSSQL instance by name](#connect-to-mssql-instance-by-name)
 - [Use Windows Authentication with MSSQL and WiltonDB](#use-windows-authentication-with-mssql-and-wiltondb)
 - [Import data into WiltonDB](#import-data-into-wiltondb)
 - [Command-line interface to Data Transfer tool](#command-line-interface-to-data-transfer-tool)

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

![05](https://github.com/user-attachments/assets/379c1f03-16eb-4656-a568-c96b5dd4fb79)

After database names are loaded, choose "AdventureWorks2019" in a drop-down list, table names and estimated number of rows in them will be displayed:

![02](https://github.com/wiltondb/wiltondb/assets/9497509/cc94a1b5-1f34-4b7d-aaef-ebb1bbbdb805)

We are choosing `Sales.SalesOrderDetail` and `Production.WorkOrder` tables that contain `121317` and `72591` rows. Double click corresponding rows to change the "Export" column to `YES`, choose destination directory and press "Run data export" button:

![03](https://github.com/wiltondb/wiltondb/assets/9497509/b0bb1a43-ea2e-4acb-b895-cedd6cf30392)
![04](https://github.com/wiltondb/wiltondb/assets/9497509/251e45fb-d946-4a7e-9083-34d880b1399b)

Export file is a ZIP archive that contains compressed binary records and a [format file](https://github.com/wiltondb/wiltondb/wiki/Data-import-with-bcp#create-format-file) for each exported table:

![05](https://github.com/wiltondb/wiltondb/assets/9497509/06d0ff1d-e94c-41ee-956f-9c51ff8e14da)

Note: the number of rows displayed for each table is an **estimated** number obtained from DB system catalogs. Getting actual number of rows from many tables is a relatively expensive operation. This **estimated number may be wildly different from the actual number**. When export is done from WiltonDB, the following [PostgreSQL-specific notes](https://wiki.postgresql.org/wiki/Count_estimate) are applicable. 

Connect to MSSQL instance by name
---------------------------------

MSSQL allows to connect to a DB instance by specifying an instance name (like `SQLEXPRESS`) instead of a TCP port number. In this case [SQLServer Browser](https://learn.microsoft.com/en-us/sql/tools/configuration-manager/sql-server-browser-service?view=sql-server-ver16) service is used to obtain the correct TCP port name before establishing the connection:

![02](https://github.com/user-attachments/assets/56884e8f-0543-47ab-9ff0-0f81e5a3ff4f)

To obtain TCP port number `wdb_transfer` utility requires the `SQLServer Browser` service to be running and to be accessible over UDP protocol in port 1434. Otherwise the following error is reported:

![06](https://github.com/user-attachments/assets/d544fe34-fc39-48a0-8a1a-63d144fb924c)

`wdb_transfer` also requires the TCP protocol to be enabled in SQL Server Configuration Manager:

![01](https://github.com/user-attachments/assets/869c9373-a97b-4b61-a3fe-cbe8ca1e19e1)

Otherwise the following error is reported:

![03](https://github.com/user-attachments/assets/7a6ffb15-ee84-48ea-88b1-d2e2fd76def9)

Use Windows Authentication with MSSQL and WiltonDB
--------------------------------------------------

[Windows Authentication](https://learn.microsoft.com/en-us/sql/relational-databases/security/choose-an-authentication-mode?view=sql-server-ver16#connecting-through-windows-authentication) can be used instead of login/password. To use it enable "Use Windows Authentication" checkbox:

![04](https://github.com/user-attachments/assets/abb31f79-58cf-4521-8bd5-123a9bb7129f)

Note, that for Windows Authentication to work it may be necessary to specify the "hostname" not as an IP address, but as a Windows machine name. Otherwise connection check and database names load may pass, but `bcp.exe` invocation may fail with "Cannot generate SSPI context" error.

[-T flag](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16#-t) is used when `bcp.exe` is run with Windows Authentication enabled.

To use Windows Authentication with WiltonDB it is necessary first to create the appropriate DB logins, see detail on [Windows Authentication wiki page](https://github.com/wiltondb/wiltondb/wiki/Windows-Authentication#setting-up-windows-authentication-in-wiltondb).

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

Command-line interface to Data Transfer tool
--------------------------------------------

Beginning with version `1.4.0` data transfer tool is additionally provided as a command-line utility `wdb_transfer_cli.exe` that can export all tables from the specified DB or import all table files from the specified ZIP file.

Usage:

```
> wdb_transfer_cli.exe -h
Data transfer tool for WiltonDB

Usage: wdb_transfer_cli.exe [OPTIONS] --hostname <hostname> --database <database> <command>

Arguments:
  <command>  Specifies the task to perform, either 'export' or 'import'

Options:
  -s, --hostname <hostname>        Specifies the hostname of the DB to which to connect.
  -p, --port <port>                Specifies the TCP port of the DB to which to connect.
  -n, --instance <instance>        Specifies the instance name of SQL Server to which to connect.
  -u, --username <username>        Specifies the login name used to connect to DB.
  -x, --password <password>        Specifies the password for the login ID. If this option isn't used, the password is read from WDBTRANSFERPASSWORD environment variable.
  -w, --windows_auth               Specifies that the tool connects to DB with a trusted connection using integrated security.
  -d, --database <database>        Specifies the database to connect to.
  -c, --check_certificate          Enforce the validation of the DB server certificate.
  -i, --input_file <input_file>    Specifies the path to input data file.
  -o, --output_file <output_file>  Specifies the path to output data file.
  -r, --overwrite_output_file      Overwrite existing output file.
  -h, --help                       Print help
  -V, --version                    Print version
```

Export data from WiltonDB or MSSQL connecting by username and password:

```
> wdb_transfer_cli.exe export -s 127.0.0.1 -p 1433 -u wilton -x wilton -d db1 -o db1.zip

Loading tables ...
dbo.tab1 2 rows
dbo.tab2 3 rows
Running export ...
[...]
Zipping destination directory ....
db1/
db1/dbo.tab1.bcp.zstd
db1/dbo.tab1.xml
db1/dbo.tab2.bcp.zstd
db1/dbo.tab2.xml
Export complete
```

Export data overwriting the output file (`-r` switch):

```
wdb_transfer_cli.exe export -s 127.0.0.1 -p 1433 -u wilton -x wilton -d db1 -o db1.zip -r
```

Export data using DB password from `WDBTRANSFERPASSWORD` environment variable:

```
set WDBTRANSFERPASSWORD=wilton
wdb_transfer_cli.exe export -s 127.0.0.1 -p 1433 -u wilton -d db1 -o db1.zip
```

Export data connecting to WiltonDB or MSSQL using [Windows Authentication](https://github.com/wiltondb/wiltondb/wiki/Windows-Authentication#setting-up-windows-authentication-in-wiltondb) (`-w` switch):

```
wdb_transfer_cli.exe export -s DESKTOP-JS80C9O -p 1433 -d db1 -o db1.zip -w
```

Export data from MSSQL named instance (`-n` option):

```
wdb_transfer_cli.exe export -s 127.0.0.1 -n SQLEXPRESS -u mylogin -x mypwd -d db1 -o db1.zip
```

Import data into WiltonDB or MSSQL (empty schema must be pre-created in the specified DB):

```
> wdb_transfer_cli.exe import -s 127.0.0.1 -p 1433 -u wilton -x wilton -d db1 -i db1.zip

Loading tables ...
dbo.tab1 19 B
dbo.tab2 19 B
Running import: db1.zip ...
[...]
Cleaning up work directory ....
Import complete
```