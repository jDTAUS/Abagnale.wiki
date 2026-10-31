# Abagnale Wiki

This wiki contains information regarding the Abagnale Algorithmic
Trading System.

## Packaging

It is our hope that packagers take interest and help adapt Abagnale
to more distributions. The following description is provided as a
starting point.

### Prerequisites

* ISO-C23 compatible C compiler
* yacc compatible parser generator
* PostgreSQL development files
* make or CMake

On most systems everything needed is provided in some kind of package
repository already.

#### Debian

```console
user@host:~$ apt-get install bison libecpg-dev make
```

#### OpenBSD

```console
user@host:~$ doas pkg_add libstdthreads postgresql-client
```

#### Windows

```bat
**********************************************************************
** Visual Studio 2026 Developer Command Prompt v18.8.3
** Copyright (c) 2026 Microsoft Corporation
**********************************************************************
[vcvarsall.bat] Environment initialized for: 'x64'

C:\Windows\System32>choco install nssm pkgconfiglite postgresql winflexbison
```

### Building

#### Debian

```console
user@host:~/Ports/Abagnale-0-9680$ make
user@host:~/Ports/Abagnale-0-9680$ file abagnale
abagnale: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=879200b457c34817b140c661018c04c3e8ba6277, for GNU/Linux 3.2.0, not stripped
user@host:~/Ports/Abagnale-0-9680$ file abagnalectl
abagnalectl: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=879200b457c34817b140c661018c04c3e8ba6277, for GNU/Linux 3.2.0, not stripped

```

#### OpenBSD

You'll need to edit the Makefile and add -lstdthreads to the list
of libraries to link with.

LDFLAGS+=-lstdthreads

As of this writing you also need to tweak compiler warnings by
commenting out -Werror.

#WARNINGS+=-Werror

```console
user@host:~/Ports/Abagnale-0-9680$ make
user@host:~/Ports/Abagnale-0-9680$ file abagnale
abagnale: ELF 64-bit LSB shared object, x86-64, version 1
user@host:~/Ports/Abagnale-0-9680$ file abagnalectl
abagnalectl: ELF 64-bit LSB shared object, x86-64, version 1
```

#### Windows

```bat
**********************************************************************
** Visual Studio 2026 Developer Command Prompt v18.8.3
** Copyright (c) 2026 Microsoft Corporation
**********************************************************************
[vcvarsall.bat] Environment initialized for: 'x64'


C:\Ports\Abagnale-0-9680>cmake -B build -DPostgreSQL_LIBRARY="C:\Program Files\PostgreSQL\18\lib\libpq.lib" -DPostgreSQL_INCLUDE_DIR="C:\Program Files\PostgreSQL\18\include"
C:\Ports\Abagnale-0-9680>cmake --build build --config Release
C:\Ports\Abagnale-0-9680>dir /B build\Release
abagnale.exe
abagnalectl.exe

```

### Installing

#### Debian

The following repository contains the sources of the Debian port:

https://github.com/ChristianSchulte/abagnale-port-debian

#### OpenBSD

The following repository contains the sources of the OpenBSD port:

https://github.com/ChristianSchulte/abagnale-port-openbsd

#### Windows

```bat
Microsoft Windows [Version 10.0.19045.7663]
(c) Microsoft Corporation. Alle Rechte vorbehalten.

C:\Ports\Abagnale-0-9680>echo %PROGRAMFILES%
C:\Program Files

C:\Ports\Abagnale-0-9680>echo %ALLUSERSPROFILE%
C:\ProgramData

C:\Ports\Abagnale-0-9680> mkdir "%PROGRAMFILES%\Abagnale"
C:\Ports\Abagnale-0-9680> mkdir "%ALLUSERSPROFILE%\Abagnale"
C:\Ports\Abagnale-0-9680> mkdir "%ALLUSERSPROFILE%\Abagnale\Logs"
C:\Ports\Abagnale-0-9680> mkdir "%ALLUSERSPROFILE%\Abagnale\Plots"
C:\Ports\Abagnale-0-9680> copy build\Release\abagnale.exe "%PROGRAMFILES%\Abagnale\"
C:\Ports\Abagnale-0-9680> copy build\Release\abagnalectl.exe "%PROGRAMFILES%\Abagnale\"
C:\Ports\Abagnale-0-9680> copy abagnale.conf "%ALLUSERSPROFILE%\Abagnale\"
C:\Ports\Abagnale-0-9680> psql -U postgresql
CREATE ROLE abagnale;

C:\Ports\Abagnale-0-9680> psql -U postgresql -f database-postgresql.sql
C:\Ports\Abagnale-0-9680> build\Release\abagnale.exe -v -p "%ALLUSERSPROFILE%\Abagnale\Plots"
C:\Ports\Abagnale-0-9680> nssm install Abagnale
C:\Ports\Abagnale-0-9680> nssm dump Abagnale
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe install Abagnale "C:\Program Files\Abagnale\abagnale.exe"
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppParameters "-f \\ape.vpn.schulte.it\etc\abagnale\owl.schulte.it.conf -v -I SAMPLES -i 83cdf6ec-72c1-4c8e-a06d-576e0fb5096c -p \\ape.vpn.schulte.it\var\lib\abagnale\plots"
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppDirectory "C:\Program Files\Abagnale"
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppExit Default Restart
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppEnvironmentExtra :PGPASSFILE=C:\ProgramData\Abagnale\pgpass.conf
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppEnvironmentExtra +CDP_HTTP_STALL_MILLIS=1200000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppEnvironmentExtra +BITVAVO_WS_STALL_MILLIS=1200000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppRestartDelay 300000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStdout C:\ProgramData\Abagnale\Logs\info.log
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStdoutCreationDisposition 2
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStderr C:\ProgramData\Abagnale\Logs\error.log
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStderrCreationDisposition 2
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStopMethodConsole 300000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStopMethodWindow 300000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppStopMethodThreads 300000
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppRotateFiles 1
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppRotateOnline 1
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale AppTimestampLog 1
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale Description "Algorithmic trading system"
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale DisplayName Abagnale
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale ObjectName LocalSystem
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale Start SERVICE_DEMAND_START
C:\ProgramData\chocolatey\lib\NSSM\tools\nssm.exe set Abagnale Type SERVICE_WIN32_OWN_PROCESS
C:\Ports\Abagnale-0-9680> nssm edit Abagnale
```

```bat
Microsoft Windows [Version 10.0.19045.7807]
(c) Microsoft Corporation. Alle Rechte vorbehalten.

C:\Users\schulte>type \\ape.vpn.schulte.it\etc\abagnale\owl.schulte.it.conf
database target tcp:postgresql://ape.vpn.schulte.it/ABAGNALE user abagnale
dns-v4 udp://10.66.66.1:53
#dns-v6 udp://::1:53
dns-timeout 30s
exchange coinbase cdp-api-key //ape.vpn.schulte.it/etc/abagnale/cdp_api_key.json
exchange bitvavo api-key 9b124e5652d28e2ef1c08c80b4789a17bc8712ecb9b206fbf541947e4ca06809
exchange bitvavo api-secret 313deedf8ac4d62f79a0fbea4284e62ed91647f845d6457150894c881bda051bd48f566b427f14f89fc154ad8a234b9234b6a3daa468763c251d784990c2b747

eur_return="0.0005 EUR"
btc_return="0.0005 BTC"
eth_return="0.0001 ETH"
usd_return="0.25 USD"
usdc_return="0.25 USDC"
usdt_return="0.25 USDT"
inr_return="0.25 INR"
gbp_return="0.25 GBP"
cad_return="0.25 CAD"
brl_return="0.25 BRL"
sgd_return="0.25 SGD"
aud_return="0.25 AUD"

#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-72h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-108h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-144h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-180h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-324h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-648h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-1296h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-2592h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-aud.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-brl.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-btc.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-cad.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-eth.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-eur.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-gbp.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-inr.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-sgd.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-usdc.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-usdt.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-coinbase-all-usd.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-36h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-72h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-324h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-648h.conf
#include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-1296h.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-all-eur.conf
include //ape.vpn.schulte.it/etc/abagnale/abagnale-bitvavo-all-usdc.conf
```
