**该文档仅供参考，详细请查看：**

https://gitee.com/zettadb/kunlun_scripts/blob/main/cluster/README.cn.md

> 在安装完所有的库和依赖情况下，相比于手动安装 kunlun cluster 需要30分钟到一个小时的时间安装，一键快速安装只需要10分钟就可以玩起来。 
 

**在安装之前，要确保安装环境满足以下要求：**

> 1. 所有节点所在机器须为Linux, 安装了bash, sed, gzip, python2, python2-dev等工具或者库。python 2可执行程序设置为python2
> 1. 所有集群节点所在机器已经正确设置好用户，节点将以该用户启动，该用户能够运行sudo而不需要密码。
> 1. 对于安装存储节点的机器，需要预先安装以下库(此处为ubuntu 20.04): libncurses5 libaio-dev
> 1. 对于安装计算节点的机器，需要预先安装以下库(此处为ubuntu 20.04): libncurses5 libicu66 python-setuptools gcc
> 1. 对于安装动作，需要预先将二进制发布包 ( percona-8.0.18-bin-rel.tgz, postgresql-11.5-rel.tgz,cluster_mgr_rel.tgz ) 放入当前目录. 此外，工具运行机器和节点所在机器间网络不能太慢，因为需要将发布包传递到这些机器上。 

以ubuntu为示例，可以通过sudo apt-get install的方式安装对应库，如安装python2：

![](http://www.zettadb.com/sites/default/files/inline-images/install%20python2_0.png)

>  该环境下已经安装python2，所以提示python2是最新的版本 
       
可以通过apt list --installed的方式查看已安装的库

![](http://www.zettadb.com/sites/default/files/inline-images/apt%20list%20--installed.png)

由于列出出来的已安装的库太多，用grep过滤指定库是一个比较好的办法

![](http://www.zettadb.com/sites/default/files/inline-images/grep%E8%BF%87%E6%BB%A4.png)

 

完成上述要求后，就可以开始一键快速安装kunlun cluster

以下安装是基于个人环境安装  kunlun cluster  ，仅供参考

 


1、通过git clone方式在gitee上拉kunlun-scripts包：
git cloud https://github.com/zettadb/cloudnative.git

![](http://www.zettadb.com/sites/default/files/inline-images/git%20clone.png)

 


2、cd进入 kunlun_scripts/cluster下:
cd kunlun_scripts/cluster

![](http://www.zettadb.com/sites/default/files/inline-images/cd%20kunlun_scripts%E2%80%94%E2%80%94cluster.png)



3、获取最新的版本的下载包：以0.8.3为例（如有其它最新版本请用最新版本）
 

（1）进入泽拓官网http://downloads.zettadb.com/，点击产品下载

![](http://www.zettadb.com/sites/default/files/inline-images/%E8%BF%9B%E5%85%A5%E6%B3%BD%E6%8B%93%E5%AE%98%E7%BD%91.png)

 

 

（2）点击releases/0.8.3/release-binaries,获取三个安装包的下载地址，可以通过右键--复制链接地址的方式获取：

![](http://www.zettadb.com/sites/default/files/inline-images/%E6%96%B9%E5%BC%8F%E8%8E%B7%E5%8F%96.png)

（3）在ubuntu里面使用wget方式获取三个下载包到当前cluster目录下：

![](http://www.zettadb.com/sites/default/files/inline-images/%E4%B8%8B%E8%BD%BD%E5%8C%85%E5%88%B0%E5%BD%93%E5%89%8Dcluster%E7%9B%AE%E5%BD%95%E4%B8%8B.png)




4、编辑修改配置文件install.json：（配置详情请看第5步）

**vi install.json**

 


5、现在有三个服务器，通过配置文件install.json在这三个服务器上配置集群节点：
             ** 192.168.0.1、 192.168.0.2、 192.168.0.3**

(1)设置machines：在该设置下，因为权限原因，某台服务器无法创建默认目录，或者某台服务器无法使用默认用户，则脚本会使用machines里面配置的user、basedir

![](http://www.zettadb.com/sites/default/files/inline-images/user%E5%92%8Cbasedir.png)

(2)设置Meta-node（mysql）：

![](http://www.zettadb.com/sites/default/files/inline-images/Meta-node%EF%BC%88mysql%EF%BC%89.png)

（3）设置Comp-node（Postgresql）：

![](http://www.zettadb.com/sites/default/files/inline-images/Comp-node%EF%BC%88Postgresql%EF%BC%89%EF%BC%9A.png)

（4）设置Data-node（mysql）： 

![](http://www.zettadb.com/sites/default/files/inline-images/Data-node%EF%BC%88mysql%EF%BC%89%EF%BC%9A2.png)

（5）设置clustermgr：（一般为meta-node的主节点）

![](http://www.zettadb.com/sites/default/files/inline-images/%E4%B8%80%E8%88%AC%E4%B8%BAmeta-node%E7%9A%84%E4%B8%BB%E8%8A%82%E7%82%B9%EF%BC%89.png)


**我们在配置的过程要有：**

> * 三个mysql节点，用来构成一个3副本的Meta Shard
> * 加上六个mysql节点，用来构成两个Data Shard，每个Shard有3副本
> * 三个postgresql节点，用来构成三个各自独立的节点，用来处理客户端的请求

当然，如果只有一个电脑情况下也可以把所有节点都设置成一个ip地址，端口不同就行

每个节点的data_dir要在不同目录下

 


6、一键安装集群：使用到generate_scripts.py生成脚本，action为install，config为刚刚编辑的配置文件install.json，defuser设置为默认工作用户

**defuser: 大部分或者全部机器都可以使用该用户，如无该默认用户则使用配置文件里machines的user（自己指定）**

(1)sudo python2 generate_scripts.py action=install config=install.json defuser=kunlun

(2)bash install/commands.sh

如果在该步骤被要求输入密码，设置当前账户自动验证登录，设置完毕后ssh username@host.com

ubuntu可以参考：ubuntu登录自动验证

centos可以参考:  centos登录自动验证

如果在该步骤提示  sudo：需要密码 ，可以参考 ： sudo nopasswd

![](http://www.zettadb.com/sites/default/files/inline-images/installcommands.sh_.png)

(3)耐心等待两三分钟，只要不出现  !!!FAILURES!!!  或者其它错误就代表安装成功了

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%AE%89%E8%A3%85%E6%88%90%E5%8A%9F%E4%BA%86.png)




7、一键停止集群 stop：defbase为默认工作目录，Action为stop

**defbase: 大部分或者全部机器都可以创建该默认工作目录，如无法创建默认工作目录则使用配置文件里machines的basedir（自己指定）**

(1)sudo python2 generate_scripts.py action=stop config=install.json defbase=/kunlun

(2)bash stop/commands.sh

![](http://www.zettadb.com/sites/default/files/inline-images/stop.png)




8、一键启动集群 start：action为start 

(1)sudo python2 generate_scripts.py action=start config=install.json

(2)bash start/commands.sh

![](http://www.zettadb.com/sites/default/files/inline-images/start.png)




9、一键清除集群 clean：action为clean

(1)sudo python2 generate_scripts.py action=clean config=install.json

(2)bash clean/commands.sh

使用该命令前，工作目录不可以先清除，否则脚本无法找到工作目录，无法执行该命令，使用完毕后再消除工作目录

![](http://www.zettadb.com/sites/default/files/inline-images/clean.png)