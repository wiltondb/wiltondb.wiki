**On this page:**

 - [Prerequisites](#prerequisites)
 - [AdventureWorks sample DB](#adventureworks-sample-db)
 - [Export schema to SQL file](#export-schema-to-sql-file)
 - [Import schema into WiltonDB](#import-schema-into-wiltondb)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)

AdventureWorks sample DB
------------------------

We will use [AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) sample database.

Follow [the instructions](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms#restore-to-sql-server) to restore the `AdventureWorks20xx.bak`:

![01](https://github.com/wiltondb/wiltondb/assets/9497509/ae6cf826-a745-40ac-8a0f-4d07da1ce3b5)

Export schema to SQL file
-------------------------

In SSMS right click the restored AdventureWorks20xx database and choose: "Tasks" -> "Generate Scripts ...":

![02](https://github.com/wiltondb/wiltondb/assets/9497509/6e968ad1-22d6-4db5-92a2-918ac00f1040)

Choose "Save as script file":

![03](https://github.com/wiltondb/wiltondb/assets/9497509/3cac1108-4025-42f8-8b4e-7019a9a5eb21)

Press "Advanced" button and check the "Schema only" option is selected:

![04](https://github.com/wiltondb/wiltondb/assets/9497509/fb756295-9589-4e5e-8a43-324d3dca925f)

Run the export:

![05](https://github.com/wiltondb/wiltondb/assets/9497509/ede302ed-f21c-4ca9-99ec-442d7667169c)

Resulting SQL file `aw_schema.sql` is written with size 1.12 MB. 

Import schema into WiltonDB
---------------------------

In this example we assume that MSSQL is running locally on port 1433.

[Install WiltonDB](Installing-WiltonDB) on the same machine, [change its TDS port](Changing-TDS-port-from-1433) to `7433` and open the connection to it from SSMS:

![09](https://github.com/wiltondb/wiltondb/assets/9497509/e1b91c0a-39b5-4035-88fa-a8820f163b27)

Open "New Query" for WiltonDB connection, open `aw_schema.sql` and run it:

![06](https://github.com/wiltondb/wiltondb/assets/9497509/ddbe4cd4-3dc4-44e2-a72f-56170ea06689)

Multiple error messages are generated for schema details not supported in WiltonDB. In case of AdventureWorks `ALTER DATABASE` and other errors do not prevent the majority of the schema and T-SQL stored procedures to be imported. Running this step on a database schema for your applications it makes sense to inspect the errors carefully and adjust the schema SQL file where possible. [Babelfish Compass](https://github.com/babelfish-for-postgresql/babelfish_compass#babelfish-compass) tool can be used to generate the report for schema file and rewrite some of unsupported SQL statements.

**Next: [WiltonDB Schema Export command‐line tool](WiltonDB-Schema-Export-command‐line-tool)**


