**On this page:**

 - [Scripting on Linux and Windows](#scripting-on-linux-and-windows)
 - [Creating example database](#creating-example-database)
 - [Performing backup](#performing-backup)
 - [DB name rewriting in backup files](#db-name-rewriting-in-backup-files)
 - [Creating server roles for new DB name](#creating-server-roles-for-new-db-name)
 - [Performing restore](#performing-restore)

Scripting on Linux and Windows
------------------------------

To perform backup/restore of logical DBs without [GUI Backup tool](WiltonDB-Backup-GUI-tool), it is necessary to use the following command line utilities:

 - [pg_dump](https://www.postgresql.org/docs/15/app-pgdump.html)
 - [pgdump_toc_rewrite](https://github.com/wiltondb/pgdump_toc_rewrite)
 - [psql](https://www.postgresql.org/docs/15/app-psql.html)
 - [pg_restore](https://www.postgresql.org/docs/15/app-pgrestore.html)

All this utilities are available on both Linux and Windows, in this example we will use Bash scripting on Linux for simplicity,
usage on Windows (with PowerShell or any other kind of scripting) will be identical.

DB server in this case can be a WiltonDB local server (running either on Windows or Linux) or Babelfish for Aurora PostgreSQL cloud server with the same major Babelfish version (Postgres version 15.x for WiltonDB 3.3).

Creating example database
-------------------------

Open a connection to WiltonDB with [sqlcmd](Using-sqlcmd-on-Linux) and run the following SQL snippet in `master` database:

```
$ sqlcmd -S 127.0.0.1,1433 -U wilton -P wilton
> 
> create database mydb1
> go
>
> create database mydb2
> use mydb2
> go
Changed database context to 'mydb2'.
>
> create table mytab1(name1 nvarchar(42))
> create table mytab2(name2 nvarchar(42))
> go
>
> insert into mytab1 values('foo')
> insert into mytab1 values('bar')
> insert into mytab1 values('baz')
> go
(1 row affected)
(1 row affected)
(1 row affected)
```

This creates two logical T-SQL databases and two tables inside the second created database.

Performing backup
-----------------

To perform the backup the same way as GUI Backup tool we will run `pg_dump` using `--format=directory` (`-F d` in short) option:

```
$ export PGPASSWORD=wilton
$ pg_dump \
    -v \
    -h 127.0.0.1 \
    -p 5432 \
    -U wilton \
    --bbf-database-name mydb2 \
    -F d \
    -Z 6 \
    -j 4 \
    -f mydb2 \
    wilton
pg_dump: last built-in OID is 16383
pg_dump: reading extensions
pg_dump: identifying extension members
pg_dump: reading schemas
...
pg_dump: finished item 6931 TABLE DATA babelfish_namespace_ext
```

A directory with 10 files is created, where `toc.dat` is a table of contents file, other 9 files contain the data of backed up tables. While we have ony 2 tables `mytab1` and `mytab2` in our example DB, additional 7 Babelfish catalog tables from `sys` schema are also included into backup:

```
$ ls ./mydb2/
6928.dat.gz  6930.dat.gz  6932.dat.gz  6934.dat.gz  6936.dat.gz
6929.dat.gz  6931.dat.gz  6933.dat.gz  6935.dat.gz  toc.dat
```

DB name rewriting in backup files
---------------------------------

When backup is restored it may be necessary to restore the logical DB under different name. For example, restore `mydb2` into `mydb2_backed_up_last_thursday` DB. Such functionality is not natively supported in `pg_dump` or `pg_restore`, besides that
Babelfish (as of version `3.3`) does not support renaming logical DBs.

Lets use [pgdump_toc_rewrite utility](https://github.com/wiltondb/pgdump_toc_rewrite/releases) to change the name in backup files:

Get the portable Linux binary from GitHub:

```
$ curl -LO https://github.com/wiltondb/pgdump_toc_rewrite/releases/download/1.0.1/pgdump_toc_rewrite
$ chmod 755 pgdump_toc_rewrite
$ ./pgdump_toc_rewrite -h
Changes Babelfish logical DB name in pg_dump files
...
```

Before rewriting DB name in backup files lets check how many times it is used in TOC file:

```
$ ./pgdump_toc_rewrite -p ./mydb2/toc.dat | grep mydb2 | wc -l
35
```

Rewrite DB name in backup files from `mydb2` to `mydb2_backed_up_last_thursday`:

```
$ ./pgdump_toc_rewrite -d mydb2_backed_up_last_thursday ./mydb2/toc.dat
$ ./pgdump_toc_rewrite -p ./mydb2/toc.dat | grep mydb2_backed_up_last_thursday | wc -l
34
```

Note, that DB name is rewritten in 34 occurences of 35, the remaining one corresponds to Babelfish physical DB and is not used during restore.

Creating server roles for new DB name
-------------------------------------

Besides the catalog table entries, that were updated in backup files on the previous step, Babelfish also requires a number of [DB server roles](https://www.postgresql.org/docs/15/database-roles.html) for every logical DB. These roles are global for the whole DB cluster thus they are not included into `pg_dump` output that is produced for a particular (in our case, always for a Babelfish one) Postgres DB.

For existing logical databases these roles can be backed up using `pg_dumpall` utility. For our new DB name we can create them manully with `psql`:

```
$ psql -h 127.0.0.1 -p 5432 -U wilton -d wilton
psql (15.4 (Fedora 1:15.4.wiltondb3.3_3-2.fc38))
SSL connection (protocol: TLSv1.3, cipher: TLS_AES_256_GCM_SHA384, compression: off)
Type "help" for help.
wilton=# CREATE ROLE mydb2_backed_up_last_thursday_db_owner WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
CREATE ROLE
wilton=# CREATE ROLE mydb2_backed_up_last_thursday_dbo WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
CREATE ROLE
wilton=# CREATE ROLE mydb2_backed_up_last_thursday_guest WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
CREATE ROLE
```

Lets grant appropritate permissions to created roles:

```
wilton=# GRANT mydb2_backed_up_last_thursday_db_owner TO mydb2_backed_up_last_thursday_dbo;
GRANT ROLE
wilton=# GRANT mydb2_backed_up_last_thursday_dbo TO sysadmin;
GRANT ROLE
wilton=# GRANT mydb2_backed_up_last_thursday_guest TO sysadmin;
GRANT ROLE
wilton=# GRANT mydb2_backed_up_last_thursday_guest TO mydb2_backed_up_last_thursday_db_owner;
GRANT ROLE
```

Performing restore
------------------

Now we can run `pg_restore` on our modified backup files, note that in Babelfish 3.x restore cannot run in a parallel mode, thus `-j 1` flag is used:

```
$ pg_restore \
    -v \
    -h 127.0.0.1 \
    -p 5432 \
    -U wilton \
    -d wilton \
    -F d \
    -j 1 \
    --single-transaction \
    ./mydb2
pg_restore: connecting to database for restore
pg_restore: creating BABELFISHGUCS "BABELFISHGUCS"
pg_restore: creating SCHEMA "mydb2_backed_up_last_thursday_dbo"
...
pg_restore: creating ACL "SCHEMA mydb2_backed_up_last_thursday_guest"
```

We can check with `sqlcmd` that restored DB is there:

```
$ sqlcmd -S 127.0.0.1,1433 -U wilton -P wilton
>
> use mydb2_backed_up_last_thursday
> go
Changed database context to 'mydb2_backed_up_last_thursday'.
> select * from mytab1
> go
name1                                     
------------------------------------------
foo                                       
bar                                       
baz                                       

(3 rows affected)
```