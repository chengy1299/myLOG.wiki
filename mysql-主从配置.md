1、在主数据库上创建同步账号。
GRANT REPLICATION SLAVE,FILE ON *.* TO 'mstest'@'192.168.1.112' IDENTIFIED BY '123456';
192.168.1.112：是运行使用该用户的ip地址（从库IP）
mstest：是新创建的用户名
123456：是新创建的用户名的密码

2、配置主数据库的my.cnf
[mysqld]
server-id=1 #唯一id即可
log-bin=log
binlog-do-db=mstest      #要同步的mstest数据库,要同步多个数据库，就多加几个replicate-db-db=数据库名
binlog-ignore-db=mysql  #要忽略的数据库

3、配置从数据库的my.cnf。
[mysqld]
server-id=2
#master-host=192.168.1.111
#master-user=mstest      　　#第一步创建账号的用户名
#master-password=123456   #第一步创建账号的密码
#master-port=3306
#master-connect-retry=60
replicate-do-db=mstest        #要同步的mstest数据库,要同步多个数据库，就多加几个replicate-db-db=数据库名
replicate-ignore-db=mysql　 #要忽略的数据库　

4、从库配置-->进入mysql
stop slave;
切换到从数据库，执行
change master to master_host='172.17.0.2', master_user='slave', master_password='123456', master_port=3306, master_log_file='mysql-bin.000001', master_log_pos= 4952, master_connect_retry=30;
start slave;
show slave status \G;

5、如果有报错，在主库那边，执行：
flush logs;
show master status;
记下File, Position。

在从库端，执行：
CHANGE MASTER TO MASTER_LOG_FILE='testdbbinlog.000008',MASTER_LOG_POS=107;
slave start;
show slave status \G;

6、Got fatal error 1236 from master when reading data from binary log: 'Could not find first log file name in binary log index file'系列一：
主库添加log-bin-index 参数后，从库报这个错误：Got fatal error 1236 from master when reading data from binary log: 'Could not find first log file name in binary log index file'
Got fatal error 1236 from master when reading data from binary log: 'could not find next log'

可以
stop slave;
reset slave;
start slave;
