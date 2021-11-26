# how to use?
1. configure the environment variables.
# The host of the database
export VENUS_SLOWLOG_DB_HOST=
# the user name of the database 
export VENUS_SLOWLOG_DB_USER_NAME=
# the password of the database
export VENUS_SLOWLOG_DB_PASS=
# the port of the database
export VENUS_SLOWLOG_DB_PORT=
# the database name
export VENUS_SLOWLOG_DB_NAME=

2. create table for venus redis server,please find the sql file in the source folder.(venus-redis.sql)

3. please prepare your redis configuration file such as standard redis configuration file.

4. as default, the slow logs will not be persisted into the database, please telnet onto the redis server and use the following command to enable this function.

Trying 172.16.40.120...
Connected to 172.16.40.120.
Escape character is '^]'.
venus-slowlog-persistence 1
+OK

if you want to disable this function, please set this variable into 0.

Trying 172.16.40.120...
Connected to 172.16.40.120.
Escape character is '^]'.
venus-slowlog-persistence 0
+OK

5. you can use the following command to query the history slow logs from the database.

Trying 172.16.40.120...
Connected to 172.16.40.120.
Escape character is '^]'.
venus-slowlog-get 1
$1214
get aaa 37 
set aaa 3424324324324324324324324324234324 26 
get aaa 7 
config set slowlog-log-slower-than 1 6 
LRANGE mylist 0 599 34 
LRANGE mylist 0 599 33 
LRANGE mylist 0 599 33 
LRANGE mylist 0 599 30 
LRANGE mylist 0 599 30 
LRANGE mylist 0 599 30 

