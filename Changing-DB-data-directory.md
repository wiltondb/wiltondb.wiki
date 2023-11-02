**On this page:**

 - [Prerequisites](#prerequisites)
 - [Copying DB cluster files](#copying-db-cluster-files)
 - [Creating new Windows service](#creating-new-windows-service)
 - [Initializing new DB cluster from scratch](#initializing-new-db-cluster-from-scratch)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)

Copying DB cluster files
------------------------

By default WiltonDB stores all the DB data, metadata and configuration ("database cluster") inside `<install_dir>/data` directory.

WiltonDB Windows service is registered for the particular DB cluster path:

![dbdir_02](https://github.com/wiltondb/wiltondb/assets/9497509/884baab6-37c3-4bfe-9dd5-8d9ff84f5103)

This DB cluster directory can be copied to another directory (another drive),
before performing a copy, **make sure that WiltonDB Windows service is stopped**, after that the directory can be safely copied:

![dbdir_04](https://github.com/wiltondb/wiltondb/assets/9497509/5e8496aa-2e26-4399-bbf2-28361a407cd0)

Creating new Windows service
----------------------------

To run WiltonDB with the new DB cluster directory it is necessary to create a new Windows service specifying the path to the new directory.

Because both old and new DB clusters have the same settings and use the same TCP ports - it is not possible to run both original and custom Windows services at the same time. So stop the original `wiltondb` Windows service and change it startup to `Manual` before proceeding:

![dbdir_03](https://github.com/wiltondb/wiltondb/assets/9497509/0074db0b-3e54-42ea-bbcd-96edf318f716)

Assuming DB cluster for copied to the followin path:

```
C:\tmp\wiltondb\data
```

Use the following command (in an elevated Command Prompt) to register a new service:

```
"c:\<path_to_wiltondb_installation>\bin\pg_ctl.exe" register -N wiltondb_custom -D "C:\tmp\wiltondb\data"
```

New `wilton_custom` service will be created:

![dbdir_04](https://github.com/wiltondb/wiltondb/assets/9497509/a1b936c6-b6f5-448b-9270-55905d8422a4)

By default this new service will use `LocalSystem` "super-Administrator" account, it is advised to change this account to some less-privileged one.

![dbdir_05](https://github.com/wiltondb/wiltondb/assets/9497509/80aefe67-7a04-4b2a-a37e-ee0e7fc53b21)

Initializing new DB cluster from scratch
----------------------------------------

WiltonDB installer uses `wiltondb-setup.ps1` PowerShell script to create a database cluster during the installation. This script resides in `<install_dir>/share/installer` directory and can be used as a starting point to create a new DB cluster:

![custom_01](https://github.com/wiltondb/wiltondb/assets/9497509/15a08e2f-1bbf-46ef-86b9-51f0eee9752c)
