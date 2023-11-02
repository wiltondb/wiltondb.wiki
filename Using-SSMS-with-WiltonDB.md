**On this page:**

 - [Prerequisites](#prerequisites)
 - [Supported functionality](#supported-functionality)
 - [Installing SSMS](#installing-ssms)
 - [Opening connection](#opening-connection)
 - [Running queries](#running-queries)
 - [Browsing tables](#browsing-tables)

Prerequisites
-------------

 1. [install WiltonDB](Installing-WiltonDB)

Supported functionality
-----------------------

Microsoft SQL Server Management Studio (SSMS) can be used to connect to WiltonDB. Only the functionality covered by TDS protocol (port `1433` by default) - browsing database contensts and running SQL queries - will work from SSMS.

Additional functionality commonly used with MSSQL (like performing backups and restores) cannot be used from SSMS. In general, such maintenance tasks on WiltonDB need to be performed over PostgreSQL protocol (port `5432` by default) using [PgAdmin](Using-PgAdmin-with-WiltonDB) application. 

Installing SSMS
---------------

Download the [SSMS installer](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) and run it:

![ssms_01](https://github.com/wiltondb/wiltondb/assets/9497509/a55ed08b-51db-4245-8506-576660736f4a)

![ssms_02](https://github.com/wiltondb/wiltondb/assets/9497509/227ab1fc-4a92-4883-9cd0-b39cd685adcd)

![ssms_03](https://github.com/wiltondb/wiltondb/assets/9497509/a61f621b-70da-4a5e-984e-5551f4f60af5)

Opening connection
------------------

Start SSMS:

![connect_01](https://github.com/wiltondb/wiltondb/assets/9497509/a57f2288-0c63-4a94-a5dd-02d6b6d912cd)

Open "Connect Object Explorer" (should open automatically on startup) and add there the following details:

 - `Server type`: `Database Engine`
 - `Server name`: `127.0.0.1,1433`
 - `Authentication`: `SQL Server Authentication`
 - `Login`: `wilton`
 - `Password`: `wilton`

   Note, that the host/IP and port are delimited with a comma `,`, NOT with a colon `:`.
   
   For remote connections replace `127.0.0.1` with the remote host name (make sure that [Remote Connections](Allowing-remote-connections) are set up in WiltonDB).

   If a custom TDS port was [set up](Changing-TDS-port-from-1433) - use it instead of `1433`.

![connect_02](https://github.com/wiltondb/wiltondb/assets/9497509/9465deed-0dfa-4330-afb7-a63a998d3d0f)

Running queries
---------------

On the left tree choose: `Databases` - `System Databases` - `master` - `New Query`.

To make sure that the connection is actually established to a WiltonDB instance (not to some MSSQL instance by mistake) run the following query calling a function that does not exist in MSSQL:

```
select pg_backend_pid()
```

![connect_03](https://github.com/wiltondb/wiltondb/assets/9497509/14b4765e-dbc0-42d2-aeca-b12571f331e6)

It returns the process ID of the `postgres.exe` process that is run for the current DB connection, you can check in Task Manager that the process with this ID is actually running:

![connect_04](https://github.com/wiltondb/wiltondb/assets/9497509/1665d13e-446d-40e1-badd-b59c92883986)

Browsing tables
---------------

To check the table browsing functionality run the following SQL snippet:

```
create table tab1(name1 nvarchar(42))

insert into tab1 values('foo')
insert into tab1 values('bar')
insert into tab1 values('baz')

create table tab2(name2 nvarchar(42))
```

![connect_05](https://github.com/wiltondb/wiltondb/assets/9497509/7a1bf548-31e1-4f22-8ad6-f072d192c4b7)

After the refresh these new tables inside the `master` DB will be listed and can be browsed with `Select Top 1000 Rows`:

![connect_06](https://github.com/wiltondb/wiltondb/assets/9497509/e8d2d722-c04f-4653-8dcf-fdacb472e9bb)