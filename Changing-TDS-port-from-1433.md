**On this page:**

 - [Prerequisites](#prerequisites)
 - [Default port taken by MSSQL](#default-port-taken-by-mssql)
 - [Changing the port using Configuration tool](#changing-the-port-using-configuration-tool)
 - [Connecting to custom port from SSMS](#connecting-to-custom-port-from-ssms)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)

Default port taken by MSSQL
---------------------------

When WiltonDB installation is completed and the Windows service is started, it tries to bind to port `1433` to listen to TDS connections. If MSSQL is running on the same machine:

![tdsport_04](https://github.com/wiltondb/wiltondb/assets/9497509/0299fcc6-33a8-4a00-83d6-16d1400d298f)

then port `1433` may be alredy taken by it, you can check this in SQL Server Configuration Manager:

![tdsport_01](https://github.com/wiltondb/wiltondb/assets/9497509/7dffdc59-5ec7-4d97-98cf-091855421aba)

![tdsport_02](https://github.com/wiltondb/wiltondb/assets/9497509/386f8dea-2a49-4615-ac58-edde86d2e0db)

In this case WiltonDB service will start successfully, but will only listen on PostgreSQL `5432` port.

Changing the port using Configuration tool
------------------------------------------

Run the WiltonDB Configuration tool using `<install_dir>/bin/wdb_config.exe` path:

![config_01](https://github.com/wiltondb/wiltondb/assets/9497509/0032aa7e-d155-4530-a977-990437d74b84)

Enter the password and press "Load Settings" button:

![config_02](https://github.com/wiltondb/wiltondb/assets/9497509/c2dcd209-1c83-48bc-a81f-2eb419caef86)

In the left top drop-down menu instead of "All Settings" select "Networking Only":

![config_03](https://github.com/wiltondb/wiltondb/assets/9497509/97368417-53df-41f0-951e-8b1c7df9fcd9)

Double-click the `babelfishpg_tds.port` setting, change the value from `1433` to some other port number (for example: `7433`) and press "Apply change" button:

![config_04](https://github.com/wiltondb/wiltondb/assets/9497509/f12e3cc0-21ef-44ec-8328-8ee84d692418)

When the change is applied, note the "DB restart required: YES" message:

![config_05](https://github.com/wiltondb/wiltondb/assets/9497509/980bfb19-8eb0-4bb5-8f26-b2d8a37b5374)

Restart WiltonDB service using Windows Service Control Manager:

![config_06](https://github.com/wiltondb/wiltondb/assets/9497509/b6bc045f-4a37-45ce-93de-6c7c7818b478)

Press "Reload settings" button to check the the setting value has actually changed:

![config_07](https://github.com/wiltondb/wiltondb/assets/9497509/f06c3022-2424-422b-984c-1fb0ebc02d6d)

Connecting to custom port from SSMS
-----------------------------------

To connect to custom TDS port from SSMS use `hostname,port` syntax, note that the comma ',' is used as a delimiter instead of a colon ':':

![ssms_01](https://github.com/wiltondb/wiltondb/assets/9497509/73654c94-42fe-431e-af65-84690c908fc0)
