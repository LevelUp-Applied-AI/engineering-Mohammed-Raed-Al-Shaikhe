# Docker Notes — Day 9

## Docker Version :

Client:
Version: 29.2.1
API version: 1.53
Go version: go1.25.6
Git commit: a5c7197
Built: Mon Feb 2 17:20:16 2026
OS/Arch: windows/amd64
Context: desktop-linux

Server: Docker Desktop 4.61.0 (219004)
Engine:
Version: 29.2.1
API version: 1.53 (minimum version 1.44)
Go version: go1.25.6
Git commit: 6bc6209
Built: Mon Feb 2 17:17:24 2026
OS/Arch: linux/amd64
Experimental: false
containerd:
Version: v2.2.1
GitCommit: dea7da592f5d1d2b7755e3a161be07f43fad8f75
runc:
Version: 1.3.4
GitCommit: v1.3.4-0-gd6d73eb8
docker-init:
Version: 0.19.0
GitCommit: de40ad0

## Hello World Test :
command : docker run hello-world
Hello from Docker!
This message shows that your installation appears to be working correctly.

## Postgres Container :

Command used:

```bash
docker run -d \
  --name pg-prework \
  -e POSTGRES_PASSWORD=prework \
  -p 5432:5432 \
  postgres:15-alpine
```

## Startup Logs :

The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.utf8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/data ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... UTC
creating configuration files ... ok
running bootstrap script ... ok
sh: locale: not found
2026-03-04 08:23:35.314 UTC [35] WARNING: no usable system locales were found
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

Success. You can now start the database server using:

    pg_ctl -D /var/lib/postgresql/data -l logfile start

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
waiting for server to start....2026-03-04 08:23:39.193 UTC [41] LOG: starting PostgreSQL 15.17 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-03-04 08:23:39.259 UTC [41] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-03-04 08:23:39.300 UTC [44] LOG: database system was shut down at 2026-03-04 08:23:37 UTC
2026-03-04 08:23:39.329 UTC [41] LOG: database system is ready to accept connections
done
server started

/usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/\*

waiting for server to shut down...2026-03-04 08:23:39.501 UTC [41] LOG: received fast shutdown request
.2026-03-04 08:23:39.507 UTC [41] LOG: aborting any active transactions
2026-03-04 08:23:39.515 UTC [41] LOG: background worker "logical replication launcher" (PID 47) exited with exit code 1
2026-03-04 08:23:39.516 UTC [42] LOG: shutting down
2026-03-04 08:23:39.523 UTC [42] LOG: checkpoint starting: shutdown immediate
2026-03-04 08:23:39.628 UTC [42] LOG: checkpoint complete: wrote 3 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.012 s, sync=0.007 s, total=0.113 s; sync files=2, longest=0.004 s, average=0.004 s; distance=0 kB, estimate=0 kB
2026-03-04 08:23:39.656 UTC [41] LOG: database system is shut down
done
server stopped

PostgreSQL init process complete; ready for start up.

2026-03-04 08:23:39.797 UTC [1] LOG: starting PostgreSQL 15.17 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-03-04 08:23:39.798 UTC [1] LOG: listening on IPv4 address "0.0.0.0", port 5432
2026-03-04 08:23:39.798 UTC [1] LOG: listening on IPv6 address "::", port 5432
2026-03-04 08:23:39.814 UTC [1] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-03-04 08:23:39.842 UTC [55] LOG: database system was shut down at 2026-03-04 08:23:39 UTC
2026-03-04 08:23:39.874 UTC [1] LOG: database system is ready to accept connections

## Stop and Restart :

1.  command : docker stop pg-prework
    output : pg-prework

2.  command : docker restart pg-prework
    output : pg-prework

3.  command : docker logs pg-prework
    output :
    The files belonging to this database system will be owned by user "postgres".
    This user must also own the server process.

The database cluster will be initialized with locale "en_US.utf8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/data ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... UTC
creating configuration files ... ok
running bootstrap script ... ok
sh: locale: not found
2026-03-04 08:23:35.314 UTC [35] WARNING: no usable system locales were found
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

Success. You can now start the database server using:

    pg_ctl -D /var/lib/postgresql/data -l logfile start

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
waiting for server to start....2026-03-04 08:23:39.193 UTC [41] LOG: starting PostgreSQL 15.17 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-03-04 08:23:39.259 UTC [41] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-03-04 08:23:39.300 UTC [44] LOG: database system was shut down at 2026-03-04 08:23:37 UTC
2026-03-04 08:23:39.329 UTC [41] LOG: database system is ready to accept connections
done
server started

/usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/\*

waiting for server to shut down...2026-03-04 08:23:39.501 UTC [41] LOG: received fast shutdown request
.2026-03-04 08:23:39.507 UTC [41] LOG: aborting any active transactions
2026-03-04 08:23:39.515 UTC [41] LOG: background worker "logical replication launcher" (PID 47) exited with exit code 1
2026-03-04 08:23:39.516 UTC [42] LOG: shutting down
2026-03-04 08:23:39.523 UTC [42] LOG: checkpoint starting: shutdown immediate
2026-03-04 08:23:39.628 UTC [42] LOG: checkpoint complete: wrote 3 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.012 s, sync=0.007 s, total=0.113 s; sync files=2, longest=0.004 s, average=0.004 s; distance=0 kB, estimate=0 kB
2026-03-04 08:23:39.656 UTC [41] LOG: database system is shut down
done
server stopped

PostgreSQL init process complete; ready for start up.

2026-03-04 08:23:39.797 UTC [1] LOG: starting PostgreSQL 15.17 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-03-04 08:23:39.798 UTC [1] LOG: listening on IPv4 address "0.0.0.0", port 5432
2026-03-04 08:23:39.798 UTC [1] LOG: listening on IPv6 address "::", port 5432
2026-03-04 08:23:39.814 UTC [1] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-03-04 08:23:39.842 UTC [55] LOG: database system was shut down at 2026-03-04 08:23:39 UTC
2026-03-04 08:23:39.874 UTC [1] LOG: database system is ready to accept connections
2026-03-04 08:28:39.501 UTC [53] LOG: checkpoint starting: time
2026-03-04 08:28:43.009 UTC [53] LOG: checkpoint complete: wrote 36 buffers (0.2%); 0 WAL file(s) added, 0 removed, 0 recycled; write=3.419 s, sync=0.025 s, total=3.509 s; sync files=10, longest=0.013 s, average=0.003 s; distance=175 kB, estimate=175 kB
2026-03-04 08:29:02.329 UTC [1] LOG: received fast shutdown request
2026-03-04 08:29:02.347 UTC [1] LOG: aborting any active transactions
2026-03-04 08:29:02.383 UTC [1] LOG: background worker "logical replication launcher" (PID 58) exited with exit code 1
2026-03-04 08:29:02.397 UTC [53] LOG: shutting down
2026-03-04 08:29:02.406 UTC [53] LOG: checkpoint starting: shutdown immediate
2026-03-04 08:29:02.440 UTC [53] LOG: checkpoint complete: wrote 0 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.001 s, sync=0.001 s, total=0.044 s; sync files=0, longest=0.000 s, average=0.000 s; distance=0 kB, estimate=157 kB
2026-03-04 08:29:02.501 UTC [1] LOG: database system is shut down

PostgreSQL Database directory appears to contain a database; Skipping initialization

2026-03-04 08:30:31.537 UTC [1] LOG: starting PostgreSQL 15.17 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
2026-03-04 08:30:31.542 UTC [1] LOG: listening on IPv4 address "0.0.0.0", port 5432
2026-03-04 08:30:31.542 UTC [1] LOG: listening on IPv6 address "::", port 5432
2026-03-04 08:30:31.563 UTC [1] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-03-04 08:30:31.633 UTC [29] LOG: database system was shut down at 2026-03-04 08:29:02 UTC
2026-03-04 08:30:31.682 UTC [1] LOG: database system is ready to accept connections

## Issues Encountered :

None
