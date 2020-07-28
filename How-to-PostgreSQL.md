Will have all postgresql related learning published here.

For today, I made a replication backup using pg_basebackup.

**/etc/postgresql/11/main/pg_hba.conf**

_listen_addresses='*' _<br>
_host  all  postgres  hacksrv  md5_<br>
_host replication postgres 0.0.0.0/0 trust_

**/etc/postgresql/11/main/postgresql.conf**

_max_replication_slots = 3	# 0 was the default_

1. create master db<br>
docker run --name dev_db -p 5432:5432 -e POSTGRES_USER=mydatabase -e POSTGRES_PASSWORD=mydatabase -v /tmp/postgres:/var/postgresql/data -d postgres:11

2. validate the database<br>
postgres@hacksrv:~$ psql -h 192.168.1.197 -U mydatabase -p 5432
Password for user mydatabase:
psql (11.8 (Ubuntu 11.8-1.pgdg18.04+1))
Type "help" for help.

mydatabase=#

3. create replica<br>
edit pg_hba.conf<br>
echo 'host replication replicator 0.0.0.0/0 trust' >> /tmp/postgres/pg_hba.conf<br>
edit postgresql.conf<br>
   wal_level = host_standby<br>
   max_wal_senders = 3<br>
   hot_standby = on<br>

CREATE USER replicator REPLICATION LOGIN ENCRYPTED PASSWORD 'replpass';


5. start slave<br>
docker run --name dev_slavedb -p 5432:5432 -e POSTGRES_USER=mydatabase -e POSTGRES_PASSWORD=mydatabase -v /tmp/postgresslave:/var/postgresql/data --link dev_db:db -it postgres:11

## Migrate Oracle db to PostgrSQL
ora2pg-20.0.tar

www.gumpbox.com<br>
www.duanxinsms.com<br>