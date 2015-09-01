# New feature

## new command：replace_server
**description:** Replace a server in the pool, and update Configuration file.

**usage:** replace_server  arg1  arg2

**parameter:** arg1 is the server's ip:port to be replaced；arg2 is the new server's ip:port

**example:** replace_server  10.101.1.10:22122  10.101.1.11:22122

**limit:** Now just for redis

**resolved:** With redis master-slave replication, redis-sentinel and replace_server command, twemproxy+redis can be high-availability.

## log rotate
**description:** Split twemproxy's log file by size, and save a certain number of log files.


**usage:** Add three options for running: -R(--log-rotate)  –M(--log-file-max-size)  –C(--log-file-count).

**parameter:**

* -R used to enable log rotate. default disabled.
* -M used to set every log file's maximum size. default unit is byte, but it also can be others(now just for B/M/G/MB/GB, case insensitive). default log file size is 1GB。
* -C used to set the count of log files to save. the count can be -1, 0 and positive integer. if count=-1, save all the log files; if count=0, just save current log file; if count > 0, save count number log files expect current log file. additional log files' name is "current log file name"+"_"+"split time". default is 10.
* -M and -C worked just when -R was enabled.

**example:** Nutcracker  -d  -o  nutcracker.log  -R  -M 20MB  -C 2

**limit:** -C maximum is 200.

**resolved:** Avoid the disk to be filled.

## tcpkeepalive
**description:** Add keep-alive to check and kill dead connections.

**usage:** Add four parameters in the yml configuration file: tcpkeepalive, tcpkeepidle, tcpkeepcnt and tcpkeepintvl.

**parameter:**

* tcpkeepalive: A boolean value that controls if tcp keepalive enabled. Defaults to false.
* tcpkeepidle: The time value in msec that a connection is in idle, and then twemproxy check this connection whether dead or not.
* tcpkeepcnt: The number of tcpkeepalive attempt check if one idle connection dead times when the client always had no reply.
* tcpkeepintvl: The time value in msec that the interval between every tcpkeepalive check when the client always had no reply.

**example:**

    twem1:
      listen: 127.0.0.1:22122
      hash: fnv1a_64
      hash_tag: "{}"
      distribution: ketama
      auto_eject_hosts: true
      timeout: 400
      redis: false
      tcpkeepalive: true
      tcpkeepidle: 800
      tcpkeepcnt: 3
      tcpkeepintvl: 60
      server_connections: 5
      servers:
      - 127.0.0.1:23401:1 server1
      - 127.0.0.1:23401:1 server2
      - 127.0.0.1:23401:1 server3

**limit:**none.

**resolved:** When lvs used upon twemproxy, please enable tcpkeepalive. See: https://github.com/twitter/twemproxy/issues/329

## 管理功能
**description:**增加twemproxy的管理接口。

**usage:**开启一个端口，专门用于用户登陆管理twemproxy。在nutcracker的启动项中增加了两个选项：-A (--proxy-adm-addr)  -P (--proxy-adm-port)。
用户使用telnet登陆，即可以执行相应的新增命令（可通过help命令查看）：show_conf，show_oconf，show_pools，show_pool，show_servers，find_key，find_keys，reload_conf，set_watch，del_watch，reset_watch，show_watch。

**parameter:**

* -A选项用于指定管理接口监听的ip地址，默认为0.0.0.0。
* -P选项用于指定管理接口监听的port端口号，默认为0，不开启。

**commands:**

* show_conf：查看当前使用的配置项。不带参数。
* show_oconf：查看上一次使用的配置项。不带参数。
* show_pools：查看当前所有pool的名字。不带参数。
* show_pool：查看某个pool的详细信息。带一个参数（pool的名字）。
* show_servers：查看某个pool中包含的所有server信息。带一个参数（pool的名字）。
* find_key：获取某个key所在的server信息。带两个参数（pool的名字和要查找的key）。
* find_keys：获取某些key所在的server信息。带一些参数（pool的名字和所有要查找的key）
* reload_conf：重新加载配置文件。
* set_watch：在zookeeper设置一个watch。目前仅支持conf watch。
* del_watch：在zookeeper删除一个watch。目前仅支持conf watch。
* reset_watch：在zookeeper重新设置一个watch。目前仅支持conf watch。
* show_watch：在zookeeper查看一个watch。目前仅支持conf watch。

**example:**nutcracker  -d  -o  nutcracker.log  -A 127.0.0.1 –P 32045

**limit:**find_key和find_keys两个命令在使用的时候，输入的key不能包含空格。目前仅支持conf watch。

**resolved:**查看twemproxy当前配置，当前有无监听zookeeper等。

## 配置中心
**description:**使twemproxy在启动的时候可以从配置中心获取配置，并且当配置中心更改了配置后，twemproxy能相应的重新加载配置。

**usage:** 

* 在twemproxy编译前configure的时候要增加--with-zookeeper项。
* 在nutcracker的启动项中增加了三个选项： -S(--zk-start)  -K(--zk-keep)  -Z(--zk-path)  -z(--zk-server)。

**parameter:**

* -S选项指定twemproxy启动时配置从zookeeper获取。默认不开启。
* -K选项指定当zookeeper改变了该相应配置后，twemproxy要重新获取配置并加载。默认不开启。
* -Z选项指定twemproxy获取和监听zookeeper的配置节点名字。默认为twemproxy。
* -z选项指定zookeeper的连接地址。默认为127.0.0.1:2181。

**example:**nutcracker  -d  -o  nutcracker.log  -S -K -Z twemproxy123 -z 192.168.0.1:2181, 192.168.0.2:2181

**limit:**配置内容长度不得超过5000。

**resolved:**twemproxy的配置从zookeeper获取，并且监听zookeeper，适合一个业务中用到多个twemproxy实例的情况。

## Replication pool
**description:**使一个server pool（slave）成为另外一个server pool（master）的复制。当存在这种复制关系后，存储命令会同时发送到master pool和slave pool，如果读取命令在master pool中miss，则会穿透到slave pool进行查询并返回结果，如果在slave pool中hit到结果，则可以回写到master pool中。

**usage:**yml配置文件中增加了三个参数：replication_from, replication_mode和write_back_mode。

**parameter:**

* replication_from参数在slave pool中配置，指定一个字符串即master pool的名字，此时slave pool就成为了master pool的replication pool。 
* replication_mode参数在master pool中配置，可以指定三个值：0（默认），1和2。replication_mode作用于存储命令，当replication_mode:0，nutcracker不关心slave pool的执行结果，只返回master pool的结果给用户；当replication_mode:1，如果master pool和slave pool执行结果不一致时，记录到log文件，nutcracker只返回master pool的结果给用户；当replication_mode:2，如果master pool和slave pool执行结果不一致，nutcracker返回master pool和slave pool中最坏的结果给用户。
* write_back_mode参数在master pool中配置，可以指定两个值：0（默认）和1。write_back_mode作用于读取命令，当write_back_mode:0，穿透以后，如果在salve pool中hit结果，不回写；当write_back_mode:1，穿透以后，如果在slave pool中hit结果，回写结果到master pool中。

**example:**

    twem1:
      listen: 127.0.0.1:22122
      hash: fnv1a_64
      hash_tag: "{}"
      distribution: ketama
      auto_eject_hosts: true
      timeout: 400
      redis: false
      replication_mode: 1
      write_back_mode: 1
      server_connections: 5
      servers:
      - 127.0.0.1:23401:1 server1
      - 127.0.0.1:23401:1 server2
      - 127.0.0.1:23401:1 server3
    twem2:
      listen: 127.0.0.1:22123
      hash: fnv1a_64
      hash_tag: "{}"
      distribution: ketama
      auto_eject_hosts: true
      timeout: 400
      redis: false
      server_connections: 5
      replication_from: twem1
      servers:
      - 127.0.0.1:23402:1 server1
      - 127.0.0.1:23402:1 server2
      - 127.0.0.1:23402:1 server3
 

其中server pool twem2就是server pool twem1的replication pool。

**limit:**master pool和slave pool仅限在同一个yml配置文件。目前仅支持redis:false。暂不支持一主多从。

**resolved:**适用于避免memcache单点，防穿透问题。