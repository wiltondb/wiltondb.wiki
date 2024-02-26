**On this page:**

 - [Prerequisites](#prerequisites)
 - [Linked Servers overview](#linked-servers-overview)
 - [Registering MSSQL as a Linked Server in WiltonDB](#registering-mssql-as-a-linked-server-in-wiltondb)
 - [Querying Linked Servers](#querying-linked-servers)
 - [Specifying connection details in FreeTDS config file](#specifying-connection-details-in-freetds-config-file)
 - [Connecting to MSSQL using Windows Authentication](#connecting-to-mssql-using-windows-authentication)
 - [Troubleshooting connection problems with TDSDUMP](#troubleshooting-connection-problems-with-tdsdump)
 - [Registering WiltonDB as a Linked Server in MSSQL](#registering-wiltondb-as-a-linked-server-in-mssql)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)

Linked Servers overview
-----------------------

"Linked servers" is a [feature of MSSQL](https://learn.microsoft.com/en-us/sql/relational-databases/linked-servers/linked-servers-database-engine?view=sql-server-ver16) that allows to register external data sources (for example, remote DB instances) and to query data from these data sources using SQL.

Babelfish introduces [support for Linked Servers](https://github.com/babelfish-for-postgresql/babelfish-for-postgresql/wiki/Babelfish-Linked-Servers) in version 3.1.0. WiltonDB includes support for Linked Server beginning from version `3.3-4-7-1`.

Babelfish supports registering an instance of MSSQL as a "linked server" in Babelfish to allow running remote SQL queries against MSSQL. It also supports registering an instance of Babelfish as a "linked server" in MSSQL to query data stored in Babelfish from MSSQL. Babelfish uses [FreeTDS](https://www.freetds.org/) implementation of TDS client protocol to query MSSQL instances.

In examples below we will assume that both MSSQL and WiltonDB are installed on the same machine. And that default TDS ports are changed to `6433` for MSSQL and to `7433` for WiltonDB. And that superuser `sa` with password `sa` exists in MSSQL and default superuser `wilton` with password `wilton` is enabled in WiltonDB.

Registering MSSQL as a Linked Server in WiltonDB
------------------------------------------------

Babelfish uses [tds_fdw](https://github.com/tds-fdw/tds_fdw) [foreign data wrapper](https://www.postgresql.org/docs/15/ddl-foreign-data.html) to support linked servers. This extension need to be created to start working with linked servers. This can be done running [create extension](https://www.postgresql.org/docs/15/sql-createextension.html) command on Postgres connection, or, alternatively, using [sp_execute_postgresql](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.Babelfish.Functions.html#sp_execute_postgresql) procedure to do this on TDS connection.

Connect to WiltonDB on port `7433` from SSMS and run the following:

```sql
exec sp_execute_postgresql 'create extension tds_fdw'
```

Now we can use [sp_addlinkedserver](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addlinkedserver-transact-sql?view=sql-server-ver16) procedure to register MSSQL linked server that runs on port `6433`:

```sql
exec sp_addlinkedserver @server='mssql_remote', @provider='SQLNCLI', @datasrc='127.0.0.1:6433'
```

We can see that linked server was actually added using [sp_linkedservers](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-linkedservers-transact-sql?view=sql-server-ver16) procedure:

```sql
exec sp_linkedservers
```

To access the linked server we first need to register login and password for it using [sp_addlinkedsrvlogin](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addlinkedsrvlogin-transact-sql?view=sql-server-ver16):

```sql
exec sp_addlinkedsrvlogin @rmtsrvname='mssql_remote', @useself='False', @rmtuser='sa', @rmtpassword='sa'
```

To remove registered linked servers [sp_droplinkedsrvlogin](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-droplinkedsrvlogin-transact-sql?view=sql-server-ver16) and [sp_dropserver](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-dropserver-transact-sql?view=sql-server-ver16) procedures can be used.

Querying Linked Servers
-----------------------

Now we can run SQL queries against linked MSSQL using [OPENQUERY](https://learn.microsoft.com/en-us/sql/t-sql/functions/openquery-transact-sql?view=sql-server-ver16):

```sql
select * from openquery(mssql_remote, 'select @@version')
```

We can also query remote tables using four-part naming: `[linked_server].[database].[schema].[table]`:

```sql
select * from mssql_remote.master.sys.tables
```

With four-part naming remote tables can also be used in joins. For example, something like this can be used to list tables with the same name that exist on both local and remote servers using [sys.tables catalog](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-tables-transact-sql?view=sql-server-ver16):

```sql
select localtb.name as localtb_name, remotetb.name as remotetb_name
from sys.tables as localtb
left join mssql_remote.master.sys.tables as remotetb
on localtb.name = remotetb.name
``` 

We also can import data from remote server:

```sql
select * into local_copy_of_remote_sys_tables from mssql_remote.master.sys.tables
```

Specifying connection details in FreeTDS config file
----------------------------------------------------

When remote query is run, DB-Library API implementation from FreeTDS is used to connect to MSSQL over TDS protocol. All required libraries from FreeTDS are included with WiltonDB installer and are installed by default.

In example above we specified hostname and port in `@datasrc` argument to `sp_addlinkedsrvlogin`. We can instead specify the FreeTDS `servername` in `@datasrc` parameter like this: `@datasrc=mssql_express`.

FreeTDS uses [freetds.conf](https://www.freetds.org/userguide/freetdsconf.html) configuration file to register remote servers and other connection details. In `freetds.conf` our remote MSSQL server can be specified the following way:

```ini
[mssql_express]
host = localhost
port = 6433
```

`freetds.conf` file is optional, no config file is created by installer. So to set configuration parameters such file must be created manually.

By default FreeTDS tries to read this file on the following paths: `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\.freetds.conf` and `C:\freetds.conf`. Custom path to `freetds.conf` can be specified using `FREETDSCONF` system environment variable.

Note 1: WiltonDB Windows Service **must be restarted** to re-read environment variables.

Note 2: WiltonDB overwrites `client charset` configuration parameter from default system encoding (like `CP1252`, default in FreeTDS) to `UTF-8`. If it is required to set `client charset` parameter in `freetds.conf` it is necessary to additionally set `WILTONDB_USE_FREETDS_CONF_FOR_LINKED_SERVER_CHARSET` system environment variable that disables overwriting logic.

Connecting to MSSQL using Windows Authentication
------------------------------------------------

In the example above we've connected to MSSQL from WiltonDB using "SQL Server Authentication" - we've specified MSSQL username and password with [sp_addlinkedsrvlogin](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addlinkedsrvlogin-transact-sql?view=sql-server-ver16) call.

To use "Windows Authentication" instead of "SQL Server Authentication" and to connect to the MSSQL instance by name we need to add a linked server and specify FreeTDS "servername" as `@datasrc`: 

```sql
exec sp_addlinkedserver @server='mssql_remote', @provider='SQLNCLI', @datasrc='mssql_express'
```

Then add "mssql_express" section to [freetds.conf](https://www.freetds.org/userguide/freetdsconf.html):

```ini
[mssql_express]
host = DESKTOP-JS80C91
instance = SQLEXPRESS
```

And register linked server login without specifying username and password:

```sql
exec sp_addlinkedsrvlogin @rmtsrvname='mssql_remote', @useself='False', @rmtuser=null
```

Now running `OPENQUERY` you can see something like this in FreeTDS log file (see the next section for logging details):

```
login.c:999:using SSPI authentication for '' account
```

FreeTDS will attempt to use Windows Authentication when username is empty (like in the example above) or when username contains `\` backslash character. So, to use a particular domain user, its name can be specified as `@rmtuser=<domain_name>\<user_name>`.

Troubleshooting connection problems with TDSDUMP
------------------------------------------------

FreeTDS supports extensive logging that can be enabled using [TDSDUMP](https://www.freetds.org/userguide/logging.html#TDSDUMP) system environment variable, for example: `TDSDUMP=C:\tmp\freetds_log.txt`.

Note: WiltonDB Windows Service **must be restarted** to re-read environment variables.

Logging details can be configured using `debug flags` option, see details at the bottom of [main freetds.conf description page](https://www.freetds.org/userguide/freetdsconf.html).

Registering WiltonDB as a Linked Server in MSSQL
------------------------------------------------   

Instance of Babelfish can be registered as an ODBC linked server in MSSQL. This can be done using [sp_addlinkedserver](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addlinkedserver-transact-sql?view=sql-server-ver16) procedure, **registering in SSMS GUI with Object Explorer is NOT supported.**

To register our local instance of WiltonDB that runs on port `7433`, make sure that [Microsoft ODBC driver 18](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server?view=sql-server-ver16) is installed, connect to local MSSQL (on port `6433`) from SSMS and run the following:

```sql
exec sp_addlinkedserver @server='wiltondb_remote', @srvproduct='', @provider='MSDASQL', @provstr='DRIVER={ODBC Driver 18 for SQL Server};SERVER=127.0.0.1,7433;TrustServerCertificate=Yes'

exec sp_addlinkedsrvlogin @rmtsrvname='wiltondb_remote', @useself='False', @locallogin=NULL, @rmtuser='wilton', @rmtpassword='wilton'
```

Now we can queries against WiltonDB using [OPENQUERY](https://learn.microsoft.com/en-us/sql/t-sql/functions/openquery-transact-sql?view=sql-server-ver16) or four-part naming:

```sql
select * from openquery(wiltondb_remote, 'select pg_backend_pid()')
```

Instead of using ODBC connection string in `@provstr` parameter it is also possible to specify pre-configured ODBC DSN using `@datasrc` parameter.
