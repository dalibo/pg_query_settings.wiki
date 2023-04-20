# Benchmarking pg_query_setting v0.1

Here is a quick Bash script to benchmark pg_query_setting:

```
#!/bin/sh

PGDATA=/opt/postgresql/datas/r15
DB=benchs
SCALE=200
CLIENTS=20
JOBS=$CLIENTS
DURATION=600   # 10 minutes
REPEAT=5

echo "##### Preparing benchmark database..."
dropdb --if-exists ${DB}
createdb ${DB}
pgbench --initialize --scale ${SCALE} ${DB}
psql -Xc "CREATE EXTENSION pg_query_settings;" ${DB}

echo "##### Benchmarking without pg_query_settings"
for i in $(seq 1 ${REPEAT})
do
  pgbench --select-only --jobs ${JOBS} --client ${CLIENTS} --time ${DURATION} ${DB}
done

echo "##### Benchmarking with pg_query_settings (0 config)"
psql -Xc "ALTER SYSTEM SET shared_preload_libraries TO 'pg_query_settings';"
pg_ctl -D ${PGDATA} restart
psql -Xc "TRUNCATE pgqs_config;" ${DB}
for i in $(seq 1 ${REPEAT})
do
  pgbench --select-only --jobs ${JOBS} --client ${CLIENTS} --time ${DURATION} ${DB}
done

echo "##### Benchmarking with pg_query_settings (1k config)"
psql -Xc "TRUNCATE pgqs_config;" ${DB}
psql -Xc "INSERT INTO pgqs_config SELECT i, 'work_mem', '10MB' FROM generate_series(1,1e3) i;" ${DB}
for i in $(seq 1 ${REPEAT})
do
  pgbench --select-only --jobs ${JOBS} --client ${CLIENTS} --time ${DURATION} ${DB}
done

echo "##### Benchmarking with pg_query_settings (1M config)"
psql -Xc "TRUNCATE pgqs_config;" ${DB}
psql -Xc "INSERT INTO pgqs_config SELECT i, 'work_mem', '10MB' FROM generate_series(1,1e6) i;" ${DB}
for i in $(seq 1 ${REPEAT})
do
  pgbench --select-only --jobs ${JOBS} --client ${CLIENTS} --time ${DURATION} ${DB}
done

echo "##### Removing pg_query_setting from shared_preload_libraries"
>$PGDATA/postgresql.auto.conf
pg_ctl -D ${PGDATA} restart
```

This script creates a benchs database, and runs pgbench against it. I selected a SELECT-only benchmark and a small (3GB) database that could fit in memory, so that it only hurts CPU, which is our primary concern with this extension. `shared_buffers` is set to a bigger value (4GB).

There are 4 tests:
  * without `pg_query_settings` in `shared_preload_libraries` to have a base duration;
  * with `pg_query_settings` in `shared_preload_libraries`, but an empty config table;
  * with `pg_query_settings` in `shared_preload_libraries`, but a 1k-tuples config table;
  * with `pg_query_settings` in `shared_preload_libraries`, but a 1M-tuples config table.

Each test is executed 5 times (see the `REPEAT` variable), so that we may estimate an average duration.

All tests last 10 minutes (see the `DURATION` variable). That makes the benchmark quite long to execute (more than 3 hours).

Here are some preliminary results:

![image](https://user-images.githubusercontent.com/223410/233474489-820dd0ed-8ae4-4a2e-814a-72737b4f2092.png)

![image](https://user-images.githubusercontent.com/223410/233474696-7b96537a-9511-4e4e-9e16-1824ff87aa29.png)

Having `pg_query_settings` without additional config lead to approximately 5% decrease in performance. That was my expectation. Having `pg_query_settings` with a thousand config makes it way much higher, around 41%. Of course, a thousand configuration for queries is probably very high. But still, performance goes really bad. It's even worse with a million configuration for queries.

This is quite normal as we read the whole table each time. We don't use an index to quickly get our tuples because of our code. A quick test shows a 0.085ms via an index scan, and a 0.353ms via a table scan for a 1k-tuple config table. So we absolutely need to make use of the index :)