**On this page:**

 - [Prerequisites](#prerequisites)
 - [Bulk copy with bcp utility](#bulk-copy-with-bcp-utility)
 - [Create format file](#create-format-file)
 - [Export data from a table or view](#export-data-from-a-table-or-view)
 - [Import data into WiltonDB](#import-data-into-wiltondb)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)
 4. [Schema import with SSMS](Schema-import-with-SSMS)
 5. [Data import with sqlcmd](Data-import-with-sqlcmd)

Bulk copy with bcp utility
--------------------------

We will use [AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) sample database.

As you can see from [SQL file export example](https://github.com/wiltondb/wiltondb/wiki/Data-import-with-sqlcmd#export-data-to-sql-file), even with a sample DB the size of exported data can be very large. And written into plain text SQL this data takes even more space.

The **b**ulk **c**opy **p**rogram [utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16) (`bcp`) allows to export data from MSSQL and import it into WiltonDB. `bcp` supports many options for output file format, we will use the native binary format that should be the most compact and performant.

We will use `bcp` with `Sales.SalesOrderDetail` table from AdventureWorks DB that contains 121317 rows. 

Create format file
------------------

First we [create a format file](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/create-a-format-file-sql-server?view=sql-server-ver16) that describes the structure of `Sales.SalesOrderDetail`:

```
bcp AdventureWorks2019.Sales.SalesOrderDetail format nul -f SalesOrderDetail_format.xml -x -S 127.0.0.1,1433 -U mssql_user -P mssql_pwd -n
```

`SalesOrderDetail_format.xml` XML file will be written with the columns description:

```xml
<?xml version="1.0"?>
<BCPFORMAT xmlns="http://schemas.microsoft.com/sqlserver/2004/bulkload/format" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
 <RECORD>
  <FIELD ID="1" xsi:type="NativeFixed" LENGTH="4"/>
  <FIELD ID="2" xsi:type="NativeFixed" LENGTH="4"/>
  <FIELD ID="3" xsi:type="NCharPrefix" PREFIX_LENGTH="2" MAX_LENGTH="50" COLLATION="SQL_Latin1_General_CP1_CI_AS"/>
  <FIELD ID="4" xsi:type="NativeFixed" LENGTH="2"/>
  <FIELD ID="5" xsi:type="NativeFixed" LENGTH="4"/>
  <FIELD ID="6" xsi:type="NativeFixed" LENGTH="4"/>
  <FIELD ID="7" xsi:type="NativeFixed" LENGTH="8"/>
  <FIELD ID="8" xsi:type="NativeFixed" LENGTH="8"/>
  <FIELD ID="9" xsi:type="NativePrefix" PREFIX_LENGTH="1"/>
  <FIELD ID="10" xsi:type="NativePrefix" PREFIX_LENGTH="1"/>
  <FIELD ID="11" xsi:type="NativeFixed" LENGTH="8"/>
 </RECORD>
 <ROW>
  <COLUMN SOURCE="1" NAME="SalesOrderID" xsi:type="SQLINT"/>
  <COLUMN SOURCE="2" NAME="SalesOrderDetailID" xsi:type="SQLINT"/>
  <COLUMN SOURCE="3" NAME="CarrierTrackingNumber" xsi:type="SQLNVARCHAR"/>
  <COLUMN SOURCE="4" NAME="OrderQty" xsi:type="SQLSMALLINT"/>
  <COLUMN SOURCE="5" NAME="ProductID" xsi:type="SQLINT"/>
  <COLUMN SOURCE="6" NAME="SpecialOfferID" xsi:type="SQLINT"/>
  <COLUMN SOURCE="7" NAME="UnitPrice" xsi:type="SQLMONEY"/>
  <COLUMN SOURCE="8" NAME="UnitPriceDiscount" xsi:type="SQLMONEY"/>
  <COLUMN SOURCE="9" NAME="LineTotal" xsi:type="SQLNUMERIC" PRECISION="38" SCALE="6"/>
  <COLUMN SOURCE="10" NAME="rowguid" xsi:type="SQLUNIQUEID"/>
  <COLUMN SOURCE="11" NAME="ModifiedDate" xsi:type="SQLDATETIME"/>
 </ROW>
</BCPFORMAT>
```

Export data from a table
------------------------

Export all records from `Sales.SalesOrderDetail` into a binary file:

```
bcp AdventureWorks2019.Sales.SalesOrderDetail out SalesOrderDetail.bcp -S 127.0.0.1,1433 -U mssql_user -P mssql_pwd -f SalesOrderDetail_format.xml
[...]
121317 rows copied.
Network packet size (bytes): 4096
Clock Time (ms.) Total     : 640    Average : (189557.81 rows per sec.)
```

Resulting binary file `SalesOrderDetail.bcp` will be written with size 11 MB.

To export only some of the records from `Sales.SalesOrderDetail` table you can use [queryout option](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16#g-copy-data-from-a-query-to-a-data-file) or instead can create a view and export records through it:

```sql
create view Sales.SalesOrderDetail_view
as
select * from Sales.SalesOrderDetail
where LineTotal > 9000
```

We can export records through this `Sales.SalesOrderDetail_view` using the same format file:

```
bcp AdventureWorks2019.Sales.SalesOrderDetail_view out SalesOrderDetail_partial.bcp -S 127.0.0.1,1433 -U mssql_user -P mssql_pwd -f SalesOrderDetail_format.xml
[...]
919 rows copied.
Network packet size (bytes): 4096
Clock Time (ms.) Total     : 656    Average : (1400.91 rows per sec.)
```

Import data into WiltonDB
-------------------------

Lets empty the destination `Sales.SalesOrderDetail` table in WiltonDB:

```sql
truncate table Sales.SalesOrderDetail
```

And import all records there from `SalesOrderDetail.bcp` file:

```
bcp AdventureWorks2019.Sales.SalesOrderDetail in SalesOrderDetail.bcp -S 127.0.0.1,7433 -U wilton -P wilton -f SalesOrderDetail_format.xml -k
[...]
121317 rows copied.
Network packet size (bytes): 4096
Clock Time (ms.) Total     : 6484   Average : (18710.21 rows per sec.)
```

See also: [Command-line interface to Data Transfer tool](https://github.com/wiltondb/wiltondb/wiki/WiltonDB-Data-Transfer-GUI-tool#command-line-interface-to-data-transfer-tool)