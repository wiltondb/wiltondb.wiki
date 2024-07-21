**On this page:**

 - [Prerequisites](#prerequisites)
 - [Password storing problem](#)
 - [Windows Authentication overview](#)
 - [TCP port discovery and SQLBrowser service](#)
 - [GSS and SSPI in Postgres](#)
 - [Mapping between OS and DB logins](#)
 - [Setting up Windows Authentication in WiltonDB](#)
 - [User logins audit](#)
 - [Windows Authentication connections from other clients](#)


Prerequisites
-------------

Password storing problem
------------------------

Storing DB password in config files may be problematic from the security point of view. Especially when a desktop client application is used. Common scenario is when user should be able to login to DB from their workstation, but must not be able to copy and share DB password. At the same time, desktop app process running under this user credentials must be able to read the password and represent it in memory in plain-text form. This creates a security problem that is hard to solve.

Some of the ways to work around this problem:

 1. do not store the password at all - prompt interactive user to provide the DB password; this approach has an overhead of creating/managing DB logins for each user
 2. store password in config file in encrypted form; how to handle the encryption key depends on actual security requirements - it can vary from "the encryption key is embedded in app sources" to "store encryption key on a hardware USB token"; also password can be stored per-user with user-specific (prompted or derived) encryption key.

Usually such workarounds are either insecure or create additional friction with login process.

Windows Authentication overview
-------------------------------

Single Sign-On allows to solve the problem properly. In this case the user is assumed to be already logged into OS account (using OS password or some other security means). And when desktop application (running under this user credentials) performs login to DB, some networking authentication protocol and OS facilities are used by DB server to verify user credentials (perform authentication) and get user permissions (perform authorization).

In MSSQL Windows Integrated Authentication is the form of SIngle Sign-On when Kerberos or NTLM protocol and LSA memory access facilities are used by MSSQL instance to verify user credentials and log then in under DB account with appropriate permissions.

Excluding the cloud specifics (Entra ID etc), there are 2 main ways Windows Integrated Authentication can operate. 

When user's workstation is a standalone machine that is not controlled from Active Directory, then NTLM protocol is used. Client application requests a "security context" from OS ands sends its details to server. Server verifies the security conte, generates a "challenge" message and sends it back to client. Based on this challenge, client generates "response" message that includes OS user password/secret hash and sends it back to server to complete authentication.

In Active Directory environment either NTLM or Kerberos protocol can be used. In general the login process is similar (Kerberos specifics lie outside of the scope of this article), just the information about user credentials/permissions comes from Active Directory.

TCP port discovery and SQLBrowser service
-----------------------------------------

GSS and SSPI in Postgres
------------------------

Mapping between OS and DB logins
--------------------------------

Setting up Windows Authentication in WiltonDB
---------------------------------------------

Windows Authentication is supported in WiltonDB 3.3 beginning with update 10.15.1.

First make sure that connection can be established from SSMS using normal password login and a Windows machine name as a hostname:

![01](https://github.com/user-attachments/assets/b9f3110c-d385-4334-8c2b-f85bfe5f2334)

By default WiltonDB server is listening for TDS connections (on port `1433`) only on `127.0.0.1` IP address:

```
> netstat -na

Active Connections

  Proto  Local Address          Foreign Address        State
  ...
  TCP    127.0.0.1:1433         0.0.0.0:0              LISTENING
  TCP    127.0.0.1:5432         0.0.0.0:0              LISTENING
  ...
```

Windows machine name may be resolved not to `127.0.0.1` but to external IP address:

```
> ping -4 DESKTOP-JS80C9O

Pinging DESKTOP-JS80C9O [192.168.178.57] with 32 bytes of data:
Reply from 192.168.178.57: bytes=32 time<1ms TTL=128
...
```

In this case SSMS connection will fail with the following message:

![02](https://github.com/user-attachments/assets/a2ae2299-251c-449a-bb4f-f15343a5ac90)

To solve this `listen_addresses` configuration parameter needs to be changed from `localhost` to the corresponding machine name or to `*` value (that will enable listening on IP address `0.0.0.0`). This will effectively enable remote access to this instance of WiltonDB, it is advised to [change the password](https://github.com/wiltondb/wiltondb/wiki/Allowing-remote-connections#changing-default-password) for default superuser `wilton` before doing this. Changing this parameter requires Windows service restart:

![03](https://github.com/user-attachments/assets/a95f538d-f80f-4d57-8573-4d359fe62a97)
![04](https://github.com/user-attachments/assets/500f1971-d7dc-4fbb-85a2-32e2ae75a6e6)

The second required step is to create a DB login with name `wilton_winauth` that will be used for all OS users who will connect to DB using Windows Authentication. This `wilton_winauth` login cannot be used with password connections, password below is specified just to pass T-SQL syntax requirements, its value is unimportant:

```tsql
create login wilton_winauth with password = 'unused'
```

Now connect from SSMS using the same machine name and choosing Windows Authentication. Specifying TCP port is optional, port `1433` will be used by default:

![05](https://github.com/user-attachments/assets/83aae01b-2442-4296-ae5a-f02db1ed72a3)

After connection is established `wilton_winauth` login will be displayed in Object Explorer:

![06](https://github.com/user-attachments/assets/86d6e925-1aa4-4905-a596-4b6011199c25)

This login can create objects in `master` database (in `guest` schema), but won't have any permissions in other databases. DB users [can be created for this login](https://github.com/wiltondb/wiltondb/wiki/Logins-and-users#granting-user-permissions-for-particular-tables) in particular DBs for fine-grained permission control.

User sessions audit
-------------------

WiltonDB does NOT support neither `pg_ident.conf` OS-to-DB user mapping (like in Postgres) nor automatic import of AD users (like in MSSQL). All Windows Authentication users will be logged in under the same `wilton_winauth` DB login.

To track down which OS user has opened particular connection (identified by PID), the following record is written to server log for every successful Windows Authentication connection:

```
2024-07-13 22:20:44.163 BST [5248] LOG:  Windows integrated authentication successful for user: MicrosoftAccount\alex@wiltondb.com
```

This OS user name can also be looked up from the same session using the following query:

```tsql
select setting from pg_settings where name = 'wilton_winauth_os_user'
```
```
setting
----------------------------------
MicrosoftAccount\alex@wiltondb.com
```

The following query can be used to lookup the backend PID for current connection:

```tsql
select pg_backend_pid()
```
```
pg_backend_pid
--------------
5248
```

Windows Authentication connections from other clients
-----------------------------------------------------

The following syntax can be used to open Windows Authentication connections to WiltonDB from other client tools/libraries:

[sqlcmd](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility?view=sql-server-ver16):

```
sqlcmd -S tcp:DESKTOP-JS80C9O,1433 -C -E
```

[bcp](https://learn.microsoft.com/en-us/sql/tools/bcp-utility?view=sql-server-ver16):

```
bcp master.guest.tab1 out tab1.bcp -S tcp:DESKTOP-JS80C9O,1433 -n -T
```

[ADO.NET](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/connection-string-syntax):

```
Data Source=DESKTOP-JS80C9O,1433;Integrated Security=True;Trust Server Certificate=yes
```

[mssql-jdbc](https://github.com/microsoft/mssql-jdbc) (make sure that `mssql-jdbc_auth-x.x.x.x64.dll` is in `PATH`):

```
jdbc:sqlserver://DESKTOP-JS80C9O:1433;integratedSecurity=true;trustServerCertificate=true
```

[PyODBC](https://github.com/mkleehammer/pyodbc):

```
DRIVER={ODBC Driver 18 for SQL Server};SERVER=DESKTOP-JS80C9O,1433;Trusted_Connection=yes;TrustServerCertificate=yes
```



 