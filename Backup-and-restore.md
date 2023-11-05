**On this page:**

 - [Prerequisites](#prerequisites)
 - [File System-level backups](#file-system-level-backups)
 - [SQL-level backups over TDS connection](#sql-level-backups-over-tds-connection)
 - [Dump backups over PostgreSQL connection](#dump-backups-over-postgresql-connection)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Setup PostgreSQL connection from PgAdmin](Using-PgAdmin-with-WiltonDB)

File System-level backups
-------------------------

By default Wilton DB stores all the DB data, metadata and configuration ("database cluster") in `<install_dir>/data` directory (see [Changing DB data directory](Changing-DB-data-directory) to use different directory).

To perform a backup, **make sure that Wilton DB Windows service is stopped**:

![fs_01](https://github.com/wiltondb/wiltondb/assets/9497509/e14482db-72be-4ee1-b364-9c0481d73e66)

Then copy/archive the whole data directory: 

![fs_02](https://github.com/wiltondb/wiltondb/assets/9497509/32d8ef08-f386-4ba4-90c8-66a136c71d6d)

See mode details on FS-level backups in [PostgreSQL documentation](https://www.postgresql.org/docs/15/backup-file.html)

SQL-level backups over TDS connection
-------------------------------------

Separate tables can be backup up by generating DDL script and a set of `insert` statements (in `T-SQL` syntax) for all the data. When such backups are restored, from the point of view of Wilton DB these inserts are just ordinary inserts over TDS protocol.

`insert` statements generation in SSMS is not compatible with Wilton DB, though some other client tool (or a custom client code conecting over TDS) can be use to generate the inserts.

For example, [DBeaver](https://dbeaver.io/) tool is known to work correctly with Wilton DB (using default MSSQL JDBC drivers), see [DBeaver wiki](https://dbeaver.com/docs/wiki/Data-transfer/#export-data) for details:

![backup_02](https://github.com/wiltondb/wiltondb/assets/9497509/20182c90-6ab5-4da4-80ce-823b90836d6f)

![backup_04](https://github.com/wiltondb/wiltondb/assets/9497509/1623232c-0e54-4988-a389-b8c10ce3e4da)

In a similar (and more performant) way the [bcp utility](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16) ([usage example](Data-import-with-bcp)) can be scripted to export all tables into separate binary files.

Note, such multi-table backups over TDS connection with `bcp` or other tools **do not lock the tables for concurrent modifications**, this means that the **database must be effectively taken "offline" (no connections that can modify data) while backup is being performed** to have the consistent results.

Dump backups over PostgreSQL connection
---------------------------------------

Dump backups over PostgreSQL connection use [MVCC](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) features (automatically enable [Serializable isolation level](https://www.postgresql.org/docs/15/transaction-iso.html#XACT-SERIALIZABLE)) to allow doing consistent backups on live databases.

WiltonDB distribution includes Babelfish-modified versions of [pg_dump](https://www.postgresql.org/docs/15/app-pgdump.html) and [pg_dumpall](https://www.postgresql.org/docs/15/app-pg-dumpall.html) utilities that, in addition to starndard functionality, allow to backup the contents of Babelfish-specific system catalogs.



