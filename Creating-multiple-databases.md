**On this page:**

 - [Prerequisites](#prerequisites)
 - [Physical vs Logical databases](#physical-vs-logical-databases)
 - [Creating new database in SSMS](#creating-new-database-in-ssms)
 - [Browsing database contents in PgAdmin](#browsing-database-contents-in-pgadmin)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Setup PostgreSQL connection from PgAdmin](Using-PgAdmin-with-WiltonDB)

Physical vs Logical databases
-----------------------------

WiltonDB provides access to the same underlying DB objects over both TDS (default port `1433`) and PostgreSQL (default port `5432`) protocols.

While ordinary DB objects like tables or views are represented the same way over both connections, databases themselves are represented differently:

1. All DB objects (including databases themselves) accessible over TDS protocol are stored in a single "physical" PostgreSQL database named `wilton`

2. When new database is created over TDS port (using `create database`) a new schema `dbname_dbo` is created for it in "physical" database.

See details about the `multi-db` mode used by WiltonDB in [Babelfish documentation](https://babelfishpg.org/docs/installation/single-multiple/)).

Creating new database in SSMS
-----------------------------

Open a connection to WiltonDB from SSMS and run the following SQL snippet in `master` database:

```
create database mydb1
use mydb1

create table mytab1(name1 nvarchar(42))
create table mytab2(name2 nvarchar(42))

insert into mytab1 values('foo')
insert into mytab1 values('bar')
insert into mytab1 values('baz')
```

![createdb_01](https://github.com/wiltondb/wiltondb/assets/9497509/33c2b8d2-d65a-47cf-bc73-0d0c327c7640)

Refresh the tree on the left and check that `mydb1` database is there and its contents can be browsed (DB browsing with SSMS 19.2+ may require additional steps, see [#10](https://github.com/wiltondb/wiltondb/issues/10) for details):

![createdb_02](https://github.com/wiltondb/wiltondb/assets/9497509/28ebad10-9a79-4ce9-8d19-5fc481d297a3)

Browsing database contents in PgAdmin
-------------------------------------

Open a connection to WiltonDB from PgAdmin and navigate to `mydb1_dbo` schema in `wilton` database. Check that the same tables with the same data are available there:

![createdb_03](https://github.com/wiltondb/wiltondb/assets/9497509/5da753ed-8300-4fd8-a713-3ec416eff39b)
