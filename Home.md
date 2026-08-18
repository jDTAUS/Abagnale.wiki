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

V       =       0.9687
REVISION        =       1
PKGNAME =       abagnale-${V}
CATEGORIES      = localhost
DIST_TUPLE      +=      github jDTAUS Abagnale v0/9687 .
WRKDIST =       ${WRKDIR}/Abagnale-0-9687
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

BUILD_DATE      !=      date -u +%Y-%m-%dT%H:%M:%SZ
SUBST_VARS      =       OSREV BUILD_DATE

pre-configure:
        ${SUBST_CMD} ${WRKSRC}/version.h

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

. /etc/rc.d/rc.subr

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
@@ -87,7 +87,7 @@ PROFILE=
 LTO=
 LTO+=-flto=auto

-STANDARD=-std=c2x
+STANDARD=-std=c23

 WARNINGS=-Wall
 WARNINGS+=-Werror
@@ -102,6 +102,7 @@ WARNINGS+=-Wformat-truncation
 WARNINGS+=-Wuninitialized
 WARNINGS+=-Wshadow
 #WARNINGS+=-Wcast-qual
+WARNINGS+=-Wno-keyword-macro

 CFLAGS=$(INCLUDES) $(DEBUG) $(PROFILE) $(LTO) $(CONFIG) $(WARNINGS)
 CFLAGS+=-DMULTI_THREADED
@@ -136,6 +137,8 @@ CFLAGS+=-DWCHAR_T_UTF32
 #CFLAGS+=-DWCHAR_T_UTF8
 CFLAGS+=-pedantic
 CFLAGS+=-O3
+#CFLAGS+=-march=native
+#CFLAGS+=-mtune=native

 LDFLAGS=$(DEBUG) $(PROFILE) $(LTO)
 LDFLAGS+=-L/usr/local/lib
@@ -149,7 +152,7 @@ LDFLAGS+=-lecpg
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
@@ -36,6 +36,7 @@
 #include <signal.h>
 #include <stdlib.h>
 #include <string.h>
+#include <syslog.h>

 #define OPTPARSE_IMPLEMENTATION
 #include "optparse.h"
@@ -99,8 +100,6 @@ struct Array *restrict exchanges;
 struct Array *restrict algorithms;
 struct Array *restrict volatility_windows;

-extern bool proc_prefix_systemd;
-
 int abagnale(int argc, char *argv[]);
 int abagnalectl(int argc, char *argv[]);

@@ -163,6 +162,8 @@ int main(int argc, char *argv[]) {
   } else
     progname = String_cnew(".");

+  openlog(String_chars(progname), LOG_PID, LOG_INFO);
+
   prog_abagnale = String_cnew(ABAGNALE);
   prog_abagnalectl = String_cnew(ABAGNALECTL);
   zero = Numeric_from_int(0);
@@ -305,7 +306,8 @@ int main(int argc, char *argv[]) {

   if (!configtest) {
     if (String_equals(progname, prog_abagnale)) {
-      proc_prefix_systemd = true;
+      if (daemon(0, 0) == -1)
+        fatal("%s", strerror(errno));
       r = abagnale(argc - options.optind, argv);
     } else if (String_equals(progname, prog_abagnalectl)) {
       r = abagnalectl(argc - options.optind, argv);
@@ -354,5 +356,6 @@ int main(int argc, char *argv[]) {
   time_destroy();
   string_destroy();
   proc_destroy();
+  closelog();
   return r;
 }

user@host:/usr/ports/localhost/abagnale$ cat patches/patch-proc_c
Index: proc.c
--- proc.c.orig
+++ proc.c
@@ -28,6 +28,7 @@ mtx_t stderr_mtx;
 #endif

 #include "proc.h"
+#include "string.h"

 #include <errno.h>
 #include <limits.h>
@@ -35,20 +36,16 @@ mtx_t stderr_mtx;
 #include <stdbool.h>
 #include <stdio.h>
 #include <string.h>
+#include <syslog.h>

-bool proc_prefix_systemd = false;
-
 inline void wout(const char *restrict fmt, ...) {
   va_list ap;
 #ifdef MULTI_THREADED
   mutex_lock(&stdout_mtx);
 #endif
-  if (proc_prefix_systemd)
-    (void)fprintf(stdout, "<6>");
   va_start(ap, fmt);
-  (void)vfprintf(stdout, fmt, ap);
+  vsyslog(LOG_DAEMON | LOG_INFO, fmt, ap);
   va_end(ap);
-  (void)fflush(stdout);
 #ifdef MULTI_THREADED
   mutex_unlock(&stdout_mtx);
 #endif
@@ -59,12 +56,9 @@ inline void werr(const char *restrict fmt, ...) {
 #ifdef MULTI_THREADED
   mutex_lock(&stderr_mtx);
 #endif
-  if (proc_prefix_systemd)
-    (void)fprintf(stderr, "<3>");
   va_start(ap, fmt);
-  (void)vfprintf(stderr, fmt, ap);
+  vsyslog(LOG_DAEMON | LOG_ERR, fmt, ap);
   va_end(ap);
-  (void)fflush(stderr);
 #ifdef MULTI_THREADED
   mutex_unlock(&stderr_mtx);
 #endif

user@host:/usr/ports/localhost/abagnale$ cat patches/patch-version_h
Index: version.h
--- version.h.orig
+++ version.h
@@ -17,6 +17,6 @@
 #ifndef VERSION_H
 #define VERSION_H

-#define ABAG_REVISION "$Abagnale: v0/9687 2026-08-16 15:38:59Z $"
+#define ABAG_REVISION "Abagnale: v0/9687 2026-08-16 15:38:59Z; OpenBSD ${OSREV}/${ARCH} ${FULLPKGNAME} ${BUILD_DATE};"

 #endif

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