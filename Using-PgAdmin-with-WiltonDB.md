**On this page:**

 - [Prerequisites](#prerequisites)
 - [TDS and PostgreSQL ports](#tds-and-postgresql-ports)
 - [Installing PgAdmin4](#installing-pgadmin4)
 - [Connecting to database](#connecting-to-database)
 - [Browsing DB contents](#browsing-db-contents)

Prerequisites
-------------

 1. [install WiltonDB](Installing-WiltonDB)
 2. [check that it can be accessed with SSMS](Using-SSMS-with-WiltonDB)

TDS and PostgreSQL ports
------------------------

In addition to TDS protocol connections (port `1433` by default) WiltonDB supports connections over PostgreSQL protocol (port `5432` by default).

In general, full PostgreSQL functionality is available over the `5432` port (including backups and restores). The same data can be observed from both TDS and PostgreSQL connections. Though the caution needs to be taken with modifying the data over PostgreSQL connection and then accessing it over TDS connection. Depending on the permissions setup such data may not be visible or accessible over TDS connection, see more details on this in [Babelfish documentation](https://babelfishpg.org/docs/usage/interoperability/).

Installing PgAdmin4
-------------------

Download [PgAdmin4 for Windows installer](https://www.pgadmin.org/download/pgadmin-4-windows/) and run it:

![pgadmin_01](https://github.com/wiltondb/wiltondb/assets/9497509/7ebf4cb6-627c-42dc-826a-0caf94720732)

![pgadmin_02](https://github.com/wiltondb/wiltondb/assets/9497509/1a496c95-4426-494c-8f95-9c259e5399b1)

Complete the installation and run `pgAdmin4.exe` from the following directory:

```
C:\Program Files\pgAdmin 4\v7\runtime\
```

![pgadmin_04](https://github.com/wiltondb/wiltondb/assets/9497509/712f649d-79ce-4eb2-ab29-e8496c9d00ed)

![pgadmin_05](https://github.com/wiltondb/wiltondb/assets/9497509/2d3bff8b-8d9e-4f89-84f4-d0783751c1a2)

![pgadmin_06](https://github.com/wiltondb/wiltondb/assets/9497509/da4093eb-4621-4a3c-90fb-b9a162468b87)

Connecting to database
----------------------

On the left panel choose `Servers` - `Regiser` - `Server` and fill the following details on the `Connections` tab:

 - `Host name/address`: `127.0.0.1`
 - `Port`: `5432`
 - `Maintenance database`: `wilton`
 - `Username`: `wilton`
 - `Password`: `wilton`

![pgadmin_08](https://github.com/wiltondb/wiltondb/assets/9497509/e3942c02-5e77-4682-aea4-ee29dbb44de0)

On the left tree open `Servers` - `<connection name>` - `Databases` - `wilton` - `Schemas` - `master_dbo`:

![pgadmin_09](https://github.com/wiltondb/wiltondb/assets/9497509/b39aa24c-de3c-4b25-b998-ed67345a1392)

Browsing DB contents
--------------------

Database named `wilton` is a "physical" database that contains all the data accessible over TDS protocol. When a database with a name `foo` is created over TDS connection, its data is stored inside `foo_dbo` schema in `wilton` database, see more details in [Creating multiple databases](Creating-multiple-databases) section.

Databases and tables [created in SSMS](Using-SSMS-with-WiltonDB) can be browsed in PgAdmin in a corresponding schema:

![pgadmin_10](https://github.com/wiltondb/wiltondb/assets/9497509/c6c05547-bd0e-40fc-b9ca-11e3a6c8c2f5)

