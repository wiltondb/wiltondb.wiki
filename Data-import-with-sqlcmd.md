**On this page:**

 - [Prerequisites](#prerequisites)
 - [Export data to SQL file](#export-data-to-sql-file)
 - [Import data into WiltonDB](#import-data-into-wiltondb)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)
 4. [Schema import with SSMS](Schema-import-with-SSMS)

Export data to SQL file
-----------------------

We will use [AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) sample.

The process of exporting data to plain-text SQL file is the same as with [schema export](Schema-import-with-SSMS#export-schema-to-sql-file) just the "Types of data to script" option in "Advanced" settings needs to be changed to "Data only":

![07](https://github.com/wiltondb/wiltondb/assets/9497509/164741e8-96a7-42d5-a1ae-a38f9daaa89e)

Resulting `aw_data.sql` file is created with size 558 MB.

Import data into WiltonDB
-------------------------



**Next: [Data import with sqlcmd](Data-import-with-bcp)**