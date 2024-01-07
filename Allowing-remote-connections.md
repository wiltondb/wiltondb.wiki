**On this page:**

 - [Prerequisites](#prerequisites)
 - [Listen only on localhost by default](#listen-only-on-localhost-by-default)
 - [Changing default password](#changing-default-password)
 - [Allowing remote connections](#allowing-remote-connections)
 - [Adding Windows Firewall rule](#adding-windows-firewall-rule)

Prerequisites
-------------

 1. [Install WiltonDB](Installing-WiltonDB)
 2. [Setup TDS connection from SSMS](Using-SSMS-with-WiltonDB)
 3. [Setup PostgreSQL connection from PgAdmin](Using-PgAdmin-with-WiltonDB)

Listen only on localhost by default
-----------------------------------

When WiltonDB installation is completed and Windows service is started, both TDS (default port `1433`) and PostgreSQL (default port `5432`) listeners are bound to `127.0.0.1` (IPv6 `[::1]`) networking address and thus can be accessed only from the same machine.

Run the following in the Command Prompt to check this:

```
netstat -nta
```

![remote_01](https://github.com/wiltondb/wiltondb/assets/9497509/b1989af6-dde3-47c1-be7d-57bf81496b4a)

Changing default password
-------------------------

Before allowing remote access is is advised to change the default password for `wilton` user to some strong secret password.

Connect to WiltonDB [from PgAdmin](Using-PgAdmin-with-WiltonDB) and run the following query:

```
alter user wilton with password 'strong_password_here'
```

![pagadmin_01](https://github.com/wiltondb/wiltondb/assets/9497509/232b54c0-3fa1-46b5-8d3e-afe5d8fde82c)

Allowing remote connections
---------------------------

To allow remote connections it is necessary to change `listen_addresses` system parameter to `*` or to a specific IP address. There are multiple ways to [change system parameters](https://www.postgresql.org/docs/15/config-setting.html), this example uses GUI config tool:

Run the WiltonDB Configuration tool using `<install_dir>/bin/wdb_config.exe` path:

![config_01](https://github.com/wiltondb/wiltondb/assets/9497509/0032aa7e-d155-4530-a977-990437d74b84)

Enter the password and press "Load Settings" button:

![config_02](https://github.com/wiltondb/wiltondb/assets/9497509/c2dcd209-1c83-48bc-a81f-2eb419caef86)

In the left top drop-down menu instead of "All Settings" select "Networking Only":

![config_03](https://github.com/wiltondb/wiltondb/assets/9497509/97368417-53df-41f0-951e-8b1c7df9fcd9)

Double click the "listen_addresses" setting, change its value to `*` and press "Apply change" button:

![config_04](https://github.com/wiltondb/wiltondb/assets/9497509/5e0f8cd2-7c29-404c-b17d-e7469f1a3796)

When the change is applied, note the "DB restart required: YES" message:

![config_05](https://github.com/wiltondb/wiltondb/assets/9497509/a3b0d9c3-b69f-4829-a295-cd0f9b081258)

Restart WiltonDB service using Windows Service Control Manager:

![config_06](https://github.com/wiltondb/wiltondb/assets/9497509/b6bc045f-4a37-45ce-93de-6c7c7818b478)



Run the following in the Command Prompt to check that `0.0.0.0` address is actually used now for both `1433` and `5432` ports:

```
netstat -nta
```

![remote_05](https://github.com/wiltondb/wiltondb/assets/9497509/9a73293e-38c2-40da-bb04-ac906f3011d1)

Adding Windows Firewall rule
----------------------------

If Windows Firewall is used, a new inbound rule needs to be added to it for ports `1433` and `5432`:

![remote_06](https://github.com/wiltondb/wiltondb/assets/9497509/bcfa2f0b-ff9b-45ff-94bb-647e3854e714)

![remote_07](https://github.com/wiltondb/wiltondb/assets/9497509/7fb999f1-8bce-444b-a341-afcdb4c329b7)

![remote_08](https://github.com/wiltondb/wiltondb/assets/9497509/2ff97ee5-d94c-4743-8280-26a1ab6714c6)
