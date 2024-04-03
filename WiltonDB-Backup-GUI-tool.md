**On this page:**

 - [GUI Backup tool overview](#gui-backup-tool-overview)
 - [Create example database in SSMS](#create-example-database-in-ssms)
 - [Backup from WiltonDB](#backup-from-wiltondb)
 - [Restore DB under different name](#restore-db-under-different-name)
 - [Backup and restore with Babelfish for Aurora PostgreSQL](#backup-and-restore-with-babelfish-for-aurora-postgresql)

GUI Backup tool overview
------------------------

In PostgreSQL, [pg_dump](https://www.postgresql.org/docs/15/app-pgdump.html) utility is used to back up a single database into a file (or a set of files). In Babelfish, when [multi-db](https://babelfishpg.org/docs/installation/single-multiple/) mode is enabled, then multiple "logical" T-SQL databases live inside a single "physical" PostgreSQL database.

Modified PostgreSQL version that is used with Babelfish implements additional option [--bbf-database-name](https://github.com/babelfish-for-postgresql/postgresql_modified_for_babelfish/commit/6440423e372b08e812036344a4fa904557c9b49f) that allows to back up one single selected logical DB.

[WiltonDB Backup tool](https://github.com/wiltondb/wdb_backup) uses these modified `pg_dump` and `pg_restore` utilities under the hood, they are included with the distribution.

Backup tool requires [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) to be installed (direct download link: [VC_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)).

**Note: backed up DB can only be restored to the same major Babelfish version. Thus a backup done from WiltonDB version 3.3 can be restored back to an instance of WiltonDB 3.3 or Babelfish for Aurora PostgreSQL version 3.x.**

Note 2: this article is about GUI Windows tool used to perform backups manually. To do this on Linux or to automate backup/restore see [Scripting backup and restore operations](Scripting-backup-and-restore-operations).

Create example database in SSMS
-------------------------------

Open a connection to WiltonDB from SSMS and run the following SQL snippet in `master` database:

```
create database mydb1
create database mydb2
use mydb2

create table mytab1(name1 nvarchar(42))
create table mytab2(name2 nvarchar(42))

insert into mytab1 values('foo')
insert into mytab1 values('bar')
insert into mytab1 values('baz')
```

![101](https://github.com/wiltondb/wiltondb/assets/9497509/453433b8-69ac-4d7e-84bf-222fd2c0977f)

This creates two logical T-SQL databases and two tables inside the second created database.

Backup from WiltonDB
--------------------

Download the latest version of [Backup tool](https://github.com/wiltondb/wdb_backup/releases), unzip the directory and run `wdb_backup.exe`:

![102](https://github.com/wiltondb/wiltondb/assets/9497509/c9c0b7bb-a932-4c65-9403-8eb572fb075f)

DB connection dialog is displayed:

![103](https://github.com/wiltondb/wiltondb/assets/9497509/c6e15adf-ec3b-4824-94de-ad0741c85cee)

To perform a backup WiltonDB Backup tool uses `pg_dump` under the hood, that connects to DB using PostgreSQL protocol (default port `5432`). The "Connect DB" field is only necessary for initial connection, all subsequent backup and restore activity uses the  Babelfish physical database (`babelfishpg_tsql.database_name` readonly system property). 

Fill the connect form, test the connection to ensure it is correct and press "Load DB names" button to read the list of names of logical database to choose from for backing up.

![104](https://github.com/wiltondb/wiltondb/assets/9497509/575781a0-3afe-4133-a3ea-c4f9272e06ca)

On this form you can choose a DB name from the loaded list, the destination directory and the name of the resulting backup file.
Backup tool uses `--format=directory` option to produce a directory with a single compressed text file for every DB table (and also additional Table Of Contents - TOC file). This backup directory is written under the chosen destination directory. After that this directory is packed into a `.zip` file and deleted.

Choose `mydb2` DB from the list and press "Run backup" button:

![105](https://github.com/wiltondb/wiltondb/assets/9497509/3f0b1501-2d77-4f51-a5d6-4c0208dbb5d8)

If you unzip the resulting `mydb2.zip` file you can see 10 files there:

![106](https://github.com/wiltondb/wiltondb/assets/9497509/346c94be-6003-4314-8f97-04fa8e1f59ad)

`toc.dat` is a table of contents file, other 9 files contain the data of backed up tables. While we have ony 2 tables `mytab1` and `mytab2` in our example DB, additional 7 Babelfish catalog tables from `sys` schema are also included into backup:

![107](https://github.com/wiltondb/wiltondb/assets/9497509/aa1cd888-1182-4e32-b955-687877e71262)

Restore DB under different name
-------------------------------

When backup is restored it may be necessary to restore the logical DB under different name. For example, restore `mydb2` into `mydb2_backed_up_last_thursday` DB. Such functionality is not natively supported in `pg_dump` or `pg_restore`, besides that
Babelfish (as of version `3.3`) does not support renaming logical DBs.

To work around this limitation Backup tool uses [pgdump_toc_rewrite](https://crates.io/crates/pgdump_toc_rewrite) library that allows to change name of a logical DB in backup files. To do so, after the backup file is unzipped, Backup tool rewrites the name of logical DB in TOC file (and also in dump files of Babelfish catalog tables) before calling `pg_restore` on these file. It also creates appropriate DB roles automatically for a specified DB name.

DB name is only rewritten in the temporary unzipped directory, original `.zip` backup file renames intact and can be restored multiple times under different names.

Open the "Restore" tab of Backup tool and choose `mydb2.zip` file in file system:

![108](https://github.com/wiltondb/wiltondb/assets/9497509/711baed0-6d47-4658-a431-9fb94859eabe)

"Postgres DB" on this form is the name of the physical Babelfish DB. And "Restore into DB" is the name of the destination logical DB. If we try to restore to the same WiltonDB instance using the same `mydb2` name an error about "DB already exists" will occur:

![109](https://github.com/wiltondb/wiltondb/assets/9497509/4b0d86e8-bff9-4dd2-ba75-338df469c9c4)

Lets choose different destination DB name and run the restore:

![110](https://github.com/wiltondb/wiltondb/assets/9497509/27abd405-8575-4b82-96e2-abaaf4b7bb92)
![111](https://github.com/wiltondb/wiltondb/assets/9497509/4929be45-6c59-4c36-b333-a03e74f0bc0e)

We can check in SSMS that restored DB is available and that table data is there:

![112](https://github.com/wiltondb/wiltondb/assets/9497509/8c47e04e-b420-40ed-ae7b-bed7b9387fe9)

Backup and restore with Babelfish for Aurora PostgreSQL
-------------------------------------------------------

Backup tool supports backup/restore with both WiltonDB locally and Babelfish for Aurora PostgreSQL in a cloud. When restoring backups the same major version of Babelfish must be used, for WiltonDB 3.3 it is "Aurora PostgreSQL (Compatible with PostgreSQL 15.x)":

![113](https://github.com/wiltondb/wiltondb/assets/9497509/ebc173ff-35e5-4023-acda-779d05157632)

Please refer to [AWS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/babelfish-create.html) about creating Babelfish DB instance on Aurora. To be able to work with multiple logical databases "Multiple databases" options must be enabled:

![114](https://github.com/wiltondb/wiltondb/assets/9497509/354cb118-30f6-4681-b060-2d4bd0f62567)

After Babelfish instance is up and running, Backup tool can be used with Aurora the same way it is used with WiltonDB:

![115](https://github.com/wiltondb/wiltondb/assets/9497509/d6fc8f2d-0476-4a2b-89f2-7fcdcb288506)
