**On this page:**

 - [Prerequisites](#prerequisites)
 - [Interactive monitoring](#interactive-monitoring)
 - [PgAdmin dashboards](#pgadmin-dashboards)
 - [System statistics in PgAdmin](system-statistics-in-pgadmin)
 - [DBeaver custom dashboards](#dbeaver-custom-dashboards)
 - [Server sessions count dashboard](#server-sessions-count-dashboard)
 - [Server sessions memory usage dashboard](#server-sessions-memory-usage-dashboard)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup PostgreSQL connection from PgAdmin](Using-PgAdmin-with-WiltonDB)

Interactive monitoring
----------------------

Note, this article is about interactive monitoring during development. For production DB monitoring see [PostgreSQL wiki](https://wiki.postgresql.org/wiki/Monitoring).

When investigating DB performance problems it is necessary to get a better view of internal state of DB processes and resources consumption. When running problematic test workload it may be convenient to have live charts (dashboards) that display details about DB connections and resource consumption.

PgAdmin dashboards
------------------

PgAdmin 4 includes a number of live charts and connection list on Dashboards screen:

![09](https://github.com/wiltondb/wiltondb/assets/9497509/439697fc-1e5e-49a3-b80d-e31e02dde1f3)

System statistics in PgAdmin
----------------------------

PgAdmin also allows to see system-wide performance metrics using [system_stats](https://github.com/EnterpriseDB/system_stats) extension. When opening `Dashboards->System Statistics` screen for the first time it may show the following message:

![10](https://github.com/wiltondb/wiltondb/assets/9497509/d122d7cc-d9dd-4605-85a5-9ecf204a957c)

To enable System Statistics it is necessary to enable `system_stats` extension. With WiltonDB this extension needs to be created in `wilton` database, NOT in `postgres` database:

```pgsql
create extension system_stats
select * from pg_extension
```

After that System Statistics will be displayed:

![11](https://github.com/wiltondb/wiltondb/assets/9497509/6a6c1eed-ec40-41fd-b97a-3157600a6c18)

DBeaver custom dashboards
-------------------------

[DBeaver](https://dbeaver.io/) is a popular DB administration tool. For interactive monitoring it allows to create [live dashboards](https://github.com/dbeaver/dbeaver/wiki/Dashboards) taking the metrics from user-provided SQL queries.

To get the metrics we will use PostgreSQL connection (default port: 5432) to WiltonDB. If necessary, the same data can be obtained over TDS connection too.

Server sessions count dashboard
-------------------------------

Seeing the actual number of open connection and their status can be useful when investigation applucation connections open/close/pooling problem.

To create the dashboard in DBeaver, setup connection to WiltonDB using PostgreSQL JDBC driver:

![08](https://github.com/wiltondb/wiltondb/assets/9497509/b29562aa-ad3e-43d6-953c-edf0a50c82ae)

Establish the connection and choose `Tools->Open Dashboard`. Remove default charts (if any) and choose `Plus->Manage Charts->New chart`:

![03](https://github.com/wiltondb/wiltondb/assets/9497509/8fc00b94-ace4-40b1-9972-adb39774cbd5)
![04](https://github.com/wiltondb/wiltondb/assets/9497509/c2733eb1-4685-4556-8e7a-c7ee003b1c9b)

Paste the following query into `Queries` field. Note, query formatting will be initially broken - leave it as is, line ending will be restored automatically when this form is reopened:

```sql
select
    (select count(*) AS "Active"
		from pg_catalog.pg_stat_activity sa
		where state='active'
		and sa.application_name not like 'DBeaver%'
		and sa.application_name not like 'pgAdmin%'
		and sa.application_name not like 'Microsoft SQL Server Management Studio%'),
    (select count(*) AS "Idle"
		from pg_catalog.pg_stat_activity sa
		where state='idle'
		and sa.application_name not like 'DBeaver%'
		and sa.application_name not like 'pgAdmin%'
		and sa.application_name not like 'Microsoft SQL Server Management Studio%'),
    (select count(*) as "Total"
		from pg_catalog.pg_stat_activity sa
		where state is not null
		and sa.application_name not like 'DBeaver%'
		and sa.application_name not like 'pgAdmin%'
		and sa.application_name not like 'Microsoft SQL Server Management Studio%')
```

![02](https://github.com/wiltondb/wiltondb/assets/9497509/536d7aab-30b5-4102-ad81-5caf5c4d3912)

Add this new chart to the screen and run the workload, it should be displayed like this:

![sessions_pool](https://github.com/wiltondb/wiltondb/assets/9497509/c31a5770-f421-4385-a8bc-9b7a54c417dc)

Server sessions memory usage dashboard
--------------------------------------

When troubleshooting application problems, it may be useful not only to know the number of open sessions, but to see the PIDs of corresponding DB backend processes and their memory usage.

In DBeaver, open the connection using PostgreSQL JDBD driver, choose `Tools->Open Dashboard` and then `Plus->Manage Charts->New chart`, use the following query for it:

```sql
select
concat(sa.application_name, ' ', sa.pid) as name,
scm.memory_bytes as mem_bytes
from pg_catalog.pg_stat_activity as sa
join pg_sys_cpu_memory_by_process() as scm
on scm.pid = sa.pid
where sa.datname is not null
and sa.application_name not like 'DBeaver%'
and sa.application_name not like 'pgAdmin%'
and sa.application_name not like 'Microsoft SQL Server Management Studio%'
```

When setting the chart options, note, that `Fetch type` must be set to `rows`, NOT to `columns`:

![05](https://github.com/wiltondb/wiltondb/assets/9497509/25f0a37d-b371-4598-932d-e87e709c8535)

Add this new chart to the screen and run the workload, it should be displayed like this:

![07](https://github.com/wiltondb/wiltondb/assets/9497509/4410aae7-7216-4532-9655-019adf033236)

Note, due to the way how DBeaver handles rows data, this chart cannot be used as a "sliding chart", it accumulates all data points and needs to be reset/reopen before running the workload.
