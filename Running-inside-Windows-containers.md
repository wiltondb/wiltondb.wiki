*Note: this content is copied here from [issue-5](https://github.com/wiltondb/wiltondb/issues/5) for visibility*

**On this page:**

 - [Prerequisites](#prerequisites)
 - [Installation in container](#installation-in-container)
 - [Allow remote connections](#allow-remote-connections)
 - [Escape hatches and T-SQL scripts](#escape-hatches-and-t-sql-scripts)

Prerequisites
-------------

 1. [Docker for Windows installed](https://docs.docker.com/desktop/install/windows-install/)
 2. [Windows Server container running](https://hub.docker.com/_/microsoft-windows-server) 

Installation in container
-------------------------

To allow installation script to download WiltonDB installer from GitHub and other tools from Microsoft it is necessary to [set the TLS version](https://stackoverflow.com/a/41674736):

```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

Download and install [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist):

```
Invoke-WebRequest "https://aka.ms/vs/17/release/vc_redist.x64.exe" -OutFile "vc_redist.x64.exe"
Start-Process -filepath C:\vc_redist.x64.exe -ArgumentList "/install", "/passive", "/norestart" -Passthru | Wait-Process
Remove-Item -Force vc_redist.x64.exe
```

Download and install WiltonDB:

```
Invoke-WebRequest "https://github.com/wiltondb/wiltondb/releases/download/3.3-3-5-1/wiltondb3.3_3.5.1.msi" -OutFile "wiltondb3.3_3.5.1.msi"
Start-Process -filepath "$Env:SystemRoot\system32\msiexec.exe" -ArgumentList "/package", "C:\wiltondb3.3_3.5.1.msi", "/quiet", "/passive", "/qn", "/L*V c:\wiltondb_install_log.txt" -Passthru | Wait-Process
Remove-Item -Force wiltondb3.3_3.5.1.msi
```

At this point [DB cluster](https://www.postgresql.org/docs/15/creating-cluster.html) is created by installer and `wiltondb3.3` Windows SCM Service is up and running.

Allow remote connections
------------------------

In case of containers it is necessary to enable remote connections to allow to connect to WiltonDB from a host machine:

```
& powershell.exe -Command { $env:PGPASSWORD='wilton'; & "C:\Program Files\WiltonDB Software\wiltondb3.3\bin\psql.exe" -U wilton -c "ALTER SYSTEM SET listen_addresses TO '*'" }
Restart-Service wiltondb3.3
```

Depending on networking configuration, if remote access from outside of the host machine is required, it is strongly advised to change the default password for `wilton` DB user:

```
& powershell.exe -Command { $env:PGPASSWORD='wilton'; & "C:\Program Files\WiltonDB Software\wiltondb3.3\bin\psql.exe" -U wilton -c "ALTER USER wilton WITH PASSWORD 'strong_password_here'" }
```

Escape hatches and T-SQL scripts
--------------------------------

To configure [Babelfish escape hatches](https://babelfishpg.org/docs/usage/escape_hatches/) or to run any T-SQL scripts after installation it is necessary to install MSSQL client tools inside the container, in this example we use [go-sqlcmd](https://github.com/microsoft/go-sqlcmd) client:

```
Invoke-WebRequest "https://github.com/microsoft/go-sqlcmd/releases/download/v1.5.0/sqlcmd-x64_1.5.0-1.msi" -OutFile "sqlcmd-x64_1.5.0-1.msi"
Start-Process -filepath "$Env:SystemRoot\system32\msiexec.exe" -ArgumentList "/package", "C:\sqlcmd-x64_1.5.0-1.msi", "/quiet", "/passive", "/qn", "/norestart", "/L*V c:\sqlcmd-x64_1.5.0-1_install_log.txt" -Passthru | Wait-Process
Remove-Item -Force sqlcmd-x64_1.5.0-1.msi
```

Run T-SQL scripts:

```
& powershell.exe -Command { $env:SQLCMDPASSWORD='wilton'; & "C:\Program Files\SqlCmd\sqlcmd.exe" -S . -U wilton -Q "EXECUTE sp_babelfish_configure 'escape_hatch_nocheck_add_constraint', 'ignore', 'server'" }
Restart-Service wiltondb3.3
```
