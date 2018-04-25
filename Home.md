# MariaDB

## Active connections
```
show status where `variable_name` = 'Threads_connected';
show processlist;
```

## Repair tables

Acquire root password:
```
cat /var/lib/mysql/.mysql_root_password
```

Check all tables:
```
mysqlcheck wodby -uroot -p
```

Check one table:
```
mysqlcheck -uroot -p wodby sessions
```
If the problem exists, then execute check again. It is possible it was fixed.

https://dev.mysql.com/doc/refman/5.7/en/mysqlcheck.html

## InnoDB

InnoDB Corruption and Recovery

* https://chepri.com/blog/mysql-innodb-corruption-and-recovery/
* https://mariadb.com/kb/en/library/xtradbinnodb-recovery-modes/
* https://mariadb.com/kb/en/library/xtradbinnodb-server-system-variables/#innodb_force_recovery

Buffer pool:

* https://dba.stackexchange.com/questions/19164/what-to-set-innodb-buffer-pool-and-why/19181#19181
* https://dba.stackexchange.com/questions/27328/how-large-should-be-mysql-innodb-buffer-pool-size
