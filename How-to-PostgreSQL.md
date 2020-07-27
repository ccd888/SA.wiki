Will have all postgresql related learning published here.

For today, I made a replication backup using pg_basebackup.

**/etc/postgresql/11/main/pg_hba.conf**

_listen_addresses='*' _<br>
_host  all  postgres  hacksrv  md5_<br>
_host replication postgres 0.0.0.0/0 trust_

**/etc/postgresql/11/main/postgresql.conf**

_max_replication_slots = 3	# 0 was the default_

www.gumpbox.com<br>
www.duanxinsms.com<br>