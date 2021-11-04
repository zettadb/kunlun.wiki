昆仑数据库的计算节点支持读写存储节点的系统变量，这给用户带来很大的便利。例如，用户可以在计算节点的连接中执行一个

 > set global var=value; 

语句来设置所有后端集群的var变量的值为value。也可以通过在计算节点执行一个

 > set session var=value; 

就把当前会话（连接）中的var变量的值设置为value。


这部分功能的对应测试脚本从https://gitee.com/zettadb/kunlun.git 上面拉下来，在src/test/regression/sql/vars.sql 中，这些测例也展示了mysql变量访问的功能。

 

**功能详细介绍**


1.使 set [shard] global/session/local/PERSIST/PERSIST_only VARNAME=VALUE的语法 生效；总是假设VARNAME是mysql的；计算节点会发送SET语句给所有的存储节点去执行，且在一个session的生命期当中，所有设置过的session 变量的值会在计算节点的session里面缓存。在切换存储集群主节点后，新的主节点会使用缓存的session变量值设置给新的存储集群主节点，确保一致的会话（连接）状态。

 > set session innodb_lock_wait_timeout = 3;

![](http://www.zettadb.com/sites/default/files/inline-images/1_0.png)


设置全局变量：

> set  global innodb_lock_wait_timeout = 4; 

> set persist_only innodb_lock_wait_timeout = 11;

2.set VARNAME=VALUE 语句，在pg客户端连接的时候会默认以pg的变量名来看待他们，如果变量名不存在，则会把他们看成是mysql的session变量。在mysql客户端连接时，会默认把他们视为mysql的session变量，如果变量名不存在则把他们视为pg变量。

 > set innodb_lock_wait_timeout = 2;

![](http://www.zettadb.com/sites/default/files/inline-images/4.png)


3.计算节点会缓存mysql配对的session var-value，且如果shard连接被重新设置或者重新连接，计算节点会把缓存的变量发送给mysql节点。


4.也支持 set @@global/session/local/persist/persist_only.varname=value 语句，且总是假定为mysql变量，因为只有mysql有这样的SET语法。但因 ‘shift/reduce’冲突而不支持set @@VARNAME=VALUE。

> set @@global.innodb_lock_wait_timeout = 4;

![](http://www.zettadb.com/sites/default/files/inline-images/5.png)
 

> set @@innodb_lock_wait_timeout = 2;(不支持该语法)

![](http://www.zettadb.com/sites/default/files/inline-images/6.png)

5.支持 show [session/local/global] variables like 'wildcard-filter' 语法且总是假定是mysql变量，因为mysql才有这样的语法，pg没有。对于 'show varname' 语法总是先假定是pg变量。如果变量名不是pg变量，则被假定是mysql变量。

> show global variables like 'innodb_lock_wait_timeout'；

![](http://www.zettadb.com/sites/default/files/inline-images/7_0.png)

> show session variables like 'innodb_lock_wait_timeout';

![](http://www.zettadb.com/sites/default/files/inline-images/8.png)

> show local variables like 'innodb_lock_wait_timeout';

![](http://www.zettadb.com/sites/default/files/inline-images/9.png)

 

6.支持在kunlun 计算节点里面的选项 'show [session/global/local] variables like ' 里选择 'STRICT' 来展示只有计算节点允许访问的mysql变量。

> show local variables like 'innodb_lock_wait_timeout' strict;

![](http://www.zettadb.com/sites/default/files/inline-images/10.png)

> show session variables like 'innodb_lock_wait_timeout' strict;

![](http://www.zettadb.com/sites/default/files/inline-images/11.png)

> show global variables like 'innodb_lock_wait_timeout' strict;

![](http://www.zettadb.com/sites/default/files/inline-images/12.png)

 

7.当执行'show' 语句时会取得一个变量的值，直接发送给任意存储shard来获取他的值。

