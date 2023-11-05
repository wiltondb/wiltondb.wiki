**On this page:**

 - [Prerequisites](#prerequisites)
 - [Export data to SQL file](#export-data-to-sql-file)
 - [Import data into WiltonDB](#import-data-into-wiltondb)
 - [Partial export](#partial-export)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Changing TDS port from 1433](Changing-TDS-port-from-1433)
 4. [Schema import with SSMS](Schema-import-with-SSMS)

Export data to SQL file
-----------------------

We will use [AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms) sample database.

The process of exporting data to plain-text SQL file is the same as with [schema export](Schema-import-with-SSMS#export-schema-to-sql-file) just the "Types of data to script" option in "Advanced" settings needs to be changed to "Data only":

![07](https://github.com/wiltondb/wiltondb/assets/9497509/164741e8-96a7-42d5-a1ae-a38f9daaa89e)

Resulting `aw_data.sql` file is created with size 558 MB.

Import data into WiltonDB
-------------------------

We assume that WiltonDB is [installed](Installing-WiltonDB) on the same machine and its [TDS port is changed](Changing-TDS-port-from-1433) to `7433`.

Unlike with schema file, the data SQL file wits size of hundreds of megabytes cannot be easily opened and run from SSMS. Instead we use [sqlcmd](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility?view=sql-server-ver16&tabs=odbc%2Clinux&pivots=cs1-bash) command line utility to import AdventureWorks data into WiltonDB running it like this (note, it may be better to use [SET NOCOUNT OFF](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-nocount-transact-sql?view=sql-server-ver16) option to make output less verbose):

```
sqlcmd -S 127.0.0.1,7433 -U wilton -P wilton -d adventureworks2019 -i aw_data.sql > sqlcmd_log.txt 2>&1
``` 

After import is complete we can run the query (taken from [here](https://github.com/miraytopal/AdventureWorks-DB-SQL-Queries-and-PowerBi/blob/28cbf97f316ed4cbcfede8dfc948b0aafe2e8d67/sales-dashboard-SQL-scripts/total-sales-by-category.sql)) to check that the calculation results are the same on MSSQL and WiltonDB:

```sql
SELECT t2.ProductCategoryID, 
	   t2.Name, 
	   SUM(LineTotal) AS TotalAmount
FROM
    -- Production.ProductCategory and t1 tables are joined to get the ProductCategoryID information of the subcategories
	(SELECT c.ProductCategoryID, 
			c.Name, 
			t1.ProductSubcategoryID, 
			t1.Name AS SubName, 
			t1.ProductID
	 FROM Production.ProductCategory AS c
	 JOIN 
		  -- Production.ProductSubcategory and Production.Product tables are joined to get information of categories
	      (SELECT s.ProductCategoryID, 
				  s.ProductSubcategoryID, 
				  p.ProductID, 
				  p.Name
		   FROM Production.ProductSubcategory AS s
		   JOIN Production.Product AS p
		   ON s.ProductSubcategoryID = p.ProductSubcategoryID) AS t1
	  ON c.ProductCategoryID = t1.ProductCategoryID) AS t2
 JOIN Sales.SalesOrderDetail AS s
 ON t2.ProductID = s.ProductID
 GROUP BY t2.ProductCategoryID, t2.Name
 ORDER BY t2.ProductCategoryID;
```

Partial export
--------------

With large databases it may be not practical to export all the data into a single plain text SQL file. In this case partial export in SSMS can be used:

![08](https://github.com/wiltondb/wiltondb/assets/9497509/2584ae60-e90c-4ec9-9e03-91a89989ad23)

Alternatively, [bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16) can be used to perform the export/import in binary format. 

**Next: [Data import with sqlcmd](Data-import-with-bcp)**