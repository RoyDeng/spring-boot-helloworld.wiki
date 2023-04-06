# Introduction

MySQL replication is a process that enables data from one MySQL database server (the master) to be copied automatically to one or more MySQL database servers (the slaves). It is usually used to spread read access on multiple servers for scalability, although it can also be used for other purposes such as for failover, or analyzing data on the slave in order not to overload the master.

## Architecture

![Architecture](https://user-images.githubusercontent.com/29953421/230447854-a0aff56c-4329-4980-8eac-4db95f78c596.png)

### Master

1. Enable the binlog function of mysql in the master-slave database at the same time.
2. As long as the client has any new, modified, or deleted operations, in addition to executing normal sql in the database, it will also write a copy of sql to the binlog.

```
Note that the binlog has a size limit, the default is up to 1.1GB, and a new one will be added automatically after exceeding.
In addition, there is a separate index file, which is used to store the binlog, which is used to hit the SQL in the corresponding binlog file.
```

3. Finally, the master will start an IO thread, which is mainly used for data transmission with the IO thread of the slave.

### Slave

1. At this time, there will be two threads in the slave, one is an IO thread, which is mainly used to get SQL from the master.
2. Slave will update the corresponding index position in the local master.info every time it is fetched.
3. The other is the SQL thread, which is mainly used to execute the SQL from the master. It is not executed immediately, but put into the local relay-log of the slave first.
4. The SQL thread will always read and execute from there in a loop.

## Related Commands

### Check Slave Status

#### Status Query SQL

```sql
SHOW slave STATUS;
```

It is recommended to use the command format to view better: 

```sql
SHOW slave STATUS \G;
```

#### Ignore Error

```sql
SET GLOBAL SQL_SLAVE_SKIP_COUNTER=1;
```

A large number of SQL numbers can be skipped at one time. It is recommended to skip Error Skip one by one so as not to miss.

#### Follow Master Again

It will stop after error.

```sql
START SLAVE;
```

#### State Recognition

| Key                   | Description                                                        |
|-----------------------|--------------------------------------------------------------------|
| Master_Log_File       | IO Thread is reading Master's binlog.                              |
| Slave_IO_Running      | Whether it is synchronizing, normal is Yes.                        |
| Slave_SQL_Running     | Whether it is synchronizing, normal is Yes.                        |
| Read_Master_Log_Pos   | Where the Master Log I/O thread has read.                          |
| Relay_Log_Pos         | The current position that the Slave Log I/O thread has read.       |
| Last_Error            | Error SQL message.                                                 |
| Skip_Counter          | Next skip the SQL count.                                           |
| Exec_Master_Log_Pos   | The position since the last execution time of the master's binlog. |
| Seconds_Behind_Master | Seconds difference between master and slave.                       |

### Check Master Status

#### SHOW BINARY LOGS Syntax

```sql
SHOW BINARY LOGS;
SHOW MASTER LOGS;
```

### Example

#### Master to Slave

When doing mysqldump from Master, you can add the --master-data=1 parameter to export the current MASTER_LOG_FILE and MASTER_LOG_POS information to sql:

```bash
mysqldump --databases [DATABASE_NAME1, DATABASE_NAME2, ...] -h [INSTANCE_IP] -u [USERNAME] -p \
--master-data=1 --flush-privileges --hex-blob --skip-triggers --ignore-table [VIEW_NAME1] [...] \
--default-character-set=utf8 > [SQL_FILE].sql
```

Slave's CHANGE MASTER SQL setting is:

```sql
CHANGE MASTER TO MASTER_HOST='[MASTER_IP_ADDRESS]', MASTER_USER='[REPLICATION_USER]',
MASTER_PASSWORD='[REPLICATION_PASSWORD]', MASTER_AUTO_POSITION=1;
```

```
MASTER_AUTO_POSITION option to tell the slave that transactions will be identified by GTIDs.
```

#### Dynamically Change the Slave Position

```sql
CHANGE MASTER TO MASTER_LOG_FILE='log-bin.{number}', MASTER_LOG_POS={number};
```

### Slave Disaster Relief

For example, when the Slave machine is powered off, etc. and the Slave cannot keep up with the Master, the fastest way is to import the mysqldump source and then re-follow.

#### From Master

It is easier to reload and import from the Master. The same as the above-mentioned --master-data=1, you can dump the log location:

1. Do mysqldump on Master (including master-data).
2. Slave stop slave.
3. Import Master dump sql > start slave.

#### From Slave

For example, when the Master does not want to do mysqldump on the Lock table, and there is another Slave that is working normally, then copy to the Slave:

1. Do mysqldump for normal Slave (does not support master-data).
2. View Relay_Master_Log_File&Exec_Master_Log_Pos during Lock.
3. Slave stop slave.
4. Import Slave dump sql.
5. Modify the starting position and fill in according to the information in the second step: CHANGE MASTER TO MASTER_LOG_FILE='{Relay_Master_Log_File}', MASTER_LOG_POS={Exec_Master_Log_Pos}.
6. Start slave.

This method is theoretically consistent with data, but it may also be duplicated. If there is a location error such as a duplicate key, you can skip it first.

If you use GTID, turn it off first, then turn on Skip:

```sql
/* Step: OFF <-> OFF_PERMISSIVE <-> ON_PERMISSIVE <-> ON. */
SET @@GLOBAL.GTID_MODE = OFF;
```

### Bin Log Processing and Setting

#### View Archives - mysqlbinlog

Use the mysqlbinlog Tool to enable the return of the bin log statement content, which can save the file:

```bash
mysqlbinlog mysqld-bin.000001
mysqlbinlog mysqld-bin.000562 > ~/my-bin-sql-562.txt
```

#### expire_logs_days

The number of days to keep the Bin Log. It can be set globally in /etc/mysql/my.cnf:

```
expire_logs_days = 3
```

#### Bin Log Storage Directory

Specify the Bin Log storage path, you can set log-bin in my.cnf:

```
log-bin=/path/to/new/directory/mysql-bin
```

```
mysql-bin is the file name format, it will become mysql-bin.000001
```