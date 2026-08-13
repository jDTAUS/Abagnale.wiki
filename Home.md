# Abagnale Wiki

This wiki contains information regarding the Abagnale Algorithmic
Trading System.

## Packaging

It is our hope that packagers take interest and help adapt Abagnale
to more distributions. The following description is provided as a
starting point.

### Prerequists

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

C:\Windows\System32>choco install pkgconfiglite postgresql winflexbison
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


c:\Ports\Abagnale-0-9680>cmake -B build -DPostgreSQL_LIBRARY="C:\Program Files\PostgreSQL\18\lib\libpq.lib" -DPostgreSQL_INCLUDE_DIR="C:\Program Files\PostgreSQL\18\include"
c:\Ports\Abagnale-0-9680>cmake --build build --config Release
c:\Ports\Abagnale-0-9680>dir /B build\Release
abagnale.exe
abagnalectl.exe

```

### Installing

#### Debian

TBD

#### OpenBSD

```console
user@host:/usr/ports/localhost/abagnale$ cat Makefile
COMMENT =       algorithmic trading system

V=      0.9680
PKGNAME =       abagnale-${V}
CATEGORIES      = localhost
DIST_TUPLE      +=      github jDTAUS Abagnale v0/9680 .
WRKDIST =       ${WRKDIR}/Abagnale-0-9680
HOMEPAGE        =       https://github.com/jDTAUS/Abagnale
MAINTAINER      =       Christian Schulte <cs@schulte.it>
PERMIT_PACKAGE =        Yes

# "make port-lib-depends-check" can help
WANTLIB =       c m stdthreads ecpg pgtypes

LIB_DEPENDS     =       databases/postgresql devel/libstdthreads

#MAKE_FLAGS =           ???
#MAKE_ENV =             ???
#FAKE_FLAGS =           ???
#TEST_FLAGS =           ???

do-install:
        ${INSTALL_PROGRAM} ${WRKSRC}/abagnale ${PREFIX}/bin
        ${INSTALL_PROGRAM} ${WRKSRC}/abagnalectl ${PREFIX}/bin
        ${INSTALL_DATA_DIR} ${PREFIX}/share/examples/abagnale
        ${INSTALL_DATA} ${WRKSRC}/abagnale.conf ${PREFIX}/share/examples/abagnale

.include <bsd.port.mk>

user@host:/usr/ports/localhost/abagnale$ cat pkg/DESCR
A high-performance algorithmic trading system built in ISO C for
traders and engineering teams that value deterministic execution,
transparency, and operational control.

user@host:/usr/ports/localhost/abagnale$ cat pkg/PLIST
@bin bin/abagnale
@bin bin/abagnalectl
@newgroup _abagnale:906
@newuser _abagnale:906:_abagnale::Abagnale Manager:/var/abagnale:/bin/sh
@rcscript ${RCDIR}/abagnale
@mode 0750
@owner _abagnale
@group _abagnale
var/abagnale/
@sample /var/abagnale/
share/examples/abagnale/
@sample ${SYSCONFDIR}/abagnale/
share/examples/abagnale/abagnale.conf
@sample ${SYSCONFDIR}/abagnale/abagnale.conf

user@host:/usr/ports/localhost/abagnale$ cat pkg/abagnale.login
abagnale:\
        :tc=daemon:

user@host:/usr/ports/localhost/abagnale$ cat pkg/abagnale.rc
#!/bin/ksh

daemon="${TRUEPREFIX}/bin/abagnale"
daemon_user="_abagnale"
daemon_flags="-v -p /var/abagnale/plots"
daemon_timeout=300
daemon_logger=daemon.info

. /etc/rc.d/rc.subr

rc_bg=YES
rc_reload=NO

rc_configtest() {
        # use rc_exec here since daemon_flags may contain arguments with spaces
        rc_exec "${daemon} -n ${daemon_flags}"
}

rc_cmd $1

user@host:/usr/ports/localhost/abagnale$ cat patches/patch-Makefile
Index: Makefile
--- Makefile.orig
+++ Makefile
@@ -102,6 +102,7 @@ WARNINGS+=-Wformat-truncation
 WARNINGS+=-Wuninitialized
 WARNINGS+=-Wshadow
 #WARNINGS+=-Wcast-qual
+WARNINGS+=-Wno-keyword-macro

 CFLAGS=$(INCLUDES) $(DEBUG) $(PROFILE) $(LTO) $(CONFIG) $(WARNINGS)
 CFLAGS+=-DMULTI_THREADED
@@ -149,7 +150,7 @@ LDFLAGS+=-lecpg
 LDFLAGS+=-lpgtypes

 LDFLAGS+=-lm
-#LDFLAGS+=-lstdthreads
+LDFLAGS+=-lstdthreads
 #LDFLAGS+=-lpthread

 YACCFLAGS=

user@host:/usr/ports/localhost/abagnale$ cat patches/patch-main_c
Index: main.c
--- main.c.orig
+++ main.c
@@ -99,8 +99,6 @@ struct Array *restrict exchanges;
 struct Array *restrict algorithms;
 struct Array *restrict volatility_windows;

-extern bool proc_prefix_systemd;
-
 int abagnale(int argc, char *argv[]);
 int abagnalectl(int argc, char *argv[]);

@@ -305,7 +303,6 @@ int main(int argc, char *argv[]) {

   if (!configtest) {
     if (String_equals(progname, prog_abagnale)) {
-      proc_prefix_systemd = true;
       r = abagnale(argc - options.optind, argv);
     } else if (String_equals(progname, prog_abagnalectl)) {
       r = abagnalectl(argc - options.optind, argv);

user@host:/usr/ports/localhost/abagnale$ make makesum
user@host:/usr/ports/localhost/abagnale$ make install FETCH_PACKAGES=
```

#### Windows

```bat
Microsoft Windows [Version 10.0.19045.7663]
(c) Microsoft Corporation. Alle Rechte vorbehalten.

c:\Ports\Abagnale-0-9680>echo %PROGRAMFILES%
C:\Program Files

c:\Ports\Abagnale-0-9680>echo %ALLUSERSPROFILE%
C:\ProgramData

c:\Ports\Abagnale-0-9680> mkdir "%PROGRAMFILES%\Abagnale"
c:\Ports\Abagnale-0-9680> mkdir "%ALLUSERSPROFILE%\Abagnale"
c:\Ports\Abagnale-0-9680> copy build\Release\abagnale.exe "%PROGRAMFILES%\Abagnale\"
c:\Ports\Abagnale-0-9680> copy build\Release\abagnalectl.exe "%PROGRAMFILES%\Abagnale\"
c:\Ports\Abagnale-0-9680> copy abagnale.conf "%ALLUSERSPROFILE%\Abagnale\"
c:\Ports\Abagnale-0-9680> psql -U postgresql
CREATE ROLE abagnale;

c:\Ports\Abagnale-0-9680>psql -U postgresql -f database-postgresql.sql
```