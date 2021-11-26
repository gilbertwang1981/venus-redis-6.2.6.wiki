# how to use?

### 1. configure the environment variables, including that 
VENUS_SLOWLOG_DB_HOST,VENUS_SLOWLOG_DB_USER_NAME,VENUS_SLOWLOG_DB_PASS and VENUS_SLOWLOG_DB_NAME.

### 2. create table for venus redis server,please find the sql file in the source folder.(venus-redis.sql)

### 3. please prepare your redis configuration file such as standard redis configuration file.

### 4. as default, the slow logs will not be persisted into the database, please telnet onto the redis server and use the following command to enable this function. if you want to disable this function, please set this variable into 0.

venus-slowlog-persistence 1 (enable)
venus-slowlog-persistence 0 (disable)

### 5. you can use the following command to query the history slow logs from the database.

venus-slowlog-get 1(offset)