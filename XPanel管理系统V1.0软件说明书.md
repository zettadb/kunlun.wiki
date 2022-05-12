## 一、系统概述
[TOC]

### 1.1 用途
XPanel管理系统主要用于管理Kunlun Databases Cluster，监控集群节点当前的QPS和计算机的cpu等信息。
### 1.2 功能概述
DBA管理系统主要包含登陆，首页，系统管理，集群管理，计算机管理，操作记录六大模块。 
### 1.3 运行环境
该系统运行后台于apache+PHP Version 7.4.3环境，前端使用vue编写

### 1.4代码获取途径
1. 从github上获取代码，git clone https://github.com/zettadb/Kunlun-XPanel.git；
2. monitor文件放在具有web服务的环境下，接着修改config下的database.php文件,把相应的ip和port改成自己的ip和port；
3. 本机已安装nodejs时(未安装请自行安装下),KunlunXPanel文件用cmd或者自己的编辑器打开，到src的同级目录下找到开发环境文件.env.development，把VUE_APP_BASE_API的ip和port改成自己的ip和port，生成环境的话，到.env.production下改ip和port；执行npm install，然后npm run dev运行即可。

## 二、集群管理功能介绍

### 2.1 集群管理

集群管理模块是该系统的重点功能之一，主要包含集群展示和集群列表信息两大块。集群展示页面主要展示的是单个集群的部署图信息，针对单个集群的操作；集群列表信息页面主要对整体集群进行操作，具有备份集群、恢复集群、新增集群，删除集群的功能。

#### 2.1.1 集群列表

##### 2.1.1.1 集群展示
集群展示主要展示单个集群部署图，展示的是单个集群所包含的shard和计算节点，存储节点默认隐藏，点击+号可以展开查看，如图1，图2所示。

![](/uploads/kunlundb/images/m_e429a50d9ed936a4b3a7dfb1a9446f3f_r.png) 
图1

![](/uploads/kunlundb/images/m_d214aa849408ce9ba6545fadfacbdae2_r.png) 
图2

1. 可以点击不同集群前面的redio按钮对不同集群进行切换，如图3所示。

![](/uploads/kunlundb/images/m_f53b8bb2d4669a1a577dcc567689d27d_r.png) 
图3

2. 点击集群中图标可以对该集群进行如下操作：

- 新增存储集群，选择计算机和副本数必填，副本数默认为所选机器数，如图4，图5所示；
 
![](/uploads/kunlundb/images/m_18d3bb3379a6908ec543a35be50fd265_r.png) 
图4

![](/uploads/kunlundb/images/m_4c3ab9be5aaaf3a1832638f5bf387692_r.png) 
图5
 
 - 新增计算节点，选择计算机，确认保存即可新增，如图6所示；
 
![](/uploads/kunlundb/images/m_79756244a223c50fb951fc88953b228b_r.png) 
图6

 - 新增存储节点，选择计算机，确认即可，如图7，图8所示；
 
![](/uploads/kunlundb/images/m_c052115dcad0766b60075306eeecf56f_r.png) 
图7

![](/uploads/kunlundb/images/m_2414da3ca52d02391729ae028345e8a4_r.png) 
图8

- 重做备机存储节点，选择重做的机器，和选择需要重做的备机节点，重做替换即可，如图9所示；
 
![](/uploads/kunlundb/images/m_fd093da708e7c5ac222ee81ceb384fd5_r.png) 
图9

 - 删除存储集群，点击删除即可，如图10，图11所示；
 
![](/uploads/kunlundb/images/m_f4879cdb22b357a293f1420b5f960992_r.png) 
图10

![](/uploads/kunlundb/images/m_75d7231c8847b34c5cf1b41d1a0af764_r.png) 
图11

- 存储节点启用、禁用、重启、删除、进入(即可以点击某个节点进入按钮，查看节点的Current QPS，InnoDB Buffer Pool等)，如图12所示，如点击进入，如图13，图14所示，其他操作如此，略；
 
![](/uploads/kunlundb/images/m_c557e4656127feeb7e415b76c0b50648_r.png) 
图12

![](/uploads/kunlundb/images/m_d1a8e5da26c13fc5f58e7c7da561ed9b_r.png) 
图13

![](/uploads/kunlundb/images/m_ca4880884b983bbaa11f8e865d84ff83_r.png) 
图14

- 计算节点启用、禁用、重启、删除、进入(即可以点击某个节点进入按钮，查看节点的Max Connections， Buffer ，Version等)，如图14所示，如点击进入，如图16，图17所示。
 
![](/uploads/kunlundb/images/m_cea9b0d475ef3621ead4d7e3772a6b88_r.png) 
图15

![](/uploads/kunlundb/images/m_8b77c63b361a2eb1aa3e791fefa2d221_r.png) 
图16

![](/uploads/kunlundb/images/m_0b8bd77d149ebe0a86dd0db06b647c66_r.png) 
图17

##### 2.1.1.2集群列表信息

集群列表信息页面可以新增集群，备份集群，恢复集群，删除集群四大功能模块。

###### 新增集群

新增集群，点击新增按钮，填入信息后点击确认即可新增集群如图18，图19所示。

![](/uploads/kunlundb/images/m_2a838ef2a3a09d38a7386f05efd31125_r.png) 
图18

![](/uploads/kunlundb/images/m_e5063fe97825335980bbc10910bf54a3_r.png) 
图19

新增集群成功后，如图20所示。其中选择计算机，高可用模式，shard个数，副本数，集群名称，缓冲池大小这几项为必填项，其余为可选项，点击更多按钮可以填入可选项信息，如图21，图22所示。

![](/uploads/kunlundb/images/m_a9242324935eb49973b5547ea8931f02_r.png) 
图20

![](/uploads/kunlundb/images/m_4c1308da7b62a6d06a33a25907679f2f_r.png) 
图21

![](/uploads/kunlundb/images/m_bc7d10ab8d5152a1990b82fb89aaf1b5_r.png) 
图22

1. 选择计算机，这里的计算机是从计算机管理中添加成功的计算机，如果发现选择计算机这里为空或者还没有自己想要选择的计算机，可先到计算机管理中添加计算机后 再来新增集群。
2. 高可用模式，分mgr和rbr两种。
3. Shard个数，默认为所选的机器数可修改。
4. 副本数，默认为3。
5. 集群名称，用户输入，必填项。

###### 备份集群

备份集群是对现有集群通过某种备份存储目标进行备份。备份后可以到集群备份列表中查到相关数据备份文件。

1. 备份集群的前提，系统要存在备份存储目标，如果备份存储目标为空，则不允许备份，如图23所示。具体新增备份存储目标，请查看2.5.3章节 备份存储目标管理。

![](/uploads/kunlundb/images/m_01b037108efa40dd705f8f89bb3921d4_r.png) 
图23

2. 已经添加了备份存储目标后，点击备份按钮后，会显示backup cluster working。如图24所示。

![](/uploads/kunlundb/images/m_c960b810d5088a8ac10dc4fb4405204e_r.png) 
图24

3. 备份成功后，会返回备份成功的时间。如图25所示。还可以到集群备份列表中查看刚刚2022-03-23 17:58:18这个时间备份完成的数据信息。如图26所示。

![](/uploads/kunlundb/images/m_fe23132c19aa9fccc0a02e36fc9c7d6e_r.png) 
图25

![](/uploads/kunlundb/images/m_b802589df3e86db5ec84eb3b5920083e_r.png) 
图26

4. 如果操作中途不小心刷新了页面，看不到该备份工作进行的状态时，可以到操作记录里查看刚刚备份集群是否done，或者failed。如图27所示。

![](/uploads/kunlundb/images/m_8cdd3b556551ad0735ec8253ec363d99_r.png) 
图27

###### 恢复集群

恢复集群，在所选的集群中恢复出一个新集群，新集群和原集群一样，点击恢复集群。

1. 对已存在数据备份文件的集群进行恢复集群操作。如果当前时间之前都没有备份过该集群，没办法进行集群恢复操作。如图28所示。

![](/uploads/kunlundb/images/m_ccbb8cfcfbf7e8eb903081f1619283e8_r.png) 
图28

2. 已存在数据备份文件时，点击恢复按钮，会弹出页面，选择回档时间，确认保存即可进行恢复集群操作。图29所示。
注）：选择计算机和回档时间必填项，回档时间范围为：当前时间往后一个月内有效，且不能选择早于最早备份时间，回档时间默认为当前时间。

![](/uploads/kunlundb/images/m_00c2bfa2768fccc2379a0cd0aed3f01c_r.png) 
图29

3. 填好信息后，点击确认即可恢复出一个新集群，如图30、图31所示。

![](/uploads/kunlundb/images/m_0c4ce4ea01c4a9d27560bad0dea244ad_r.png) 
图30

![](/uploads/kunlundb/images/m_ad07b8912d4ba543e596e470bfa4d7b8_r.png)
图31

###### 删除集群

删除集群，页面左上角通过集群名称搜索到需要进行删除操作的集群信息，然后点击该行右边的删除按钮删除即可。如图32，图33，图34所示，删除集群成功后，如图35所示。

注）：删除集群操作后，数据永久丢失，请谨慎操作。

![](/uploads/kunlundb/images/m_49ef223deefc044e6580fe5f5507b597_r.png) 
图32

![](/uploads/kunlundb/images/m_ee17c85fef1f8e5534ffdfbf2de6e1b0_r.png) 
图33

![](/uploads/kunlundb/images/m_3f75b78a5e42ef345096eaaf77504dc9_r.png) 
图34

![](/uploads/kunlundb/images/m_e52d6fdf7cdddf9d9cc3b32efe1777e6_r.png) 
图35

#### 2.1.2 集群备份列表

集群备份列表主要展示备份集群的列表信息。什么时候备份，备份了哪个集群等相关列表。主要用来方便查看备份数据。比如，我在集群列表中成功备份了test集群（如图36所示），那么我再进到集群备份列表中可以看到刚刚备份的集群信息（如图37所示）。
![](/uploads/kunlundb/images/m_a394c0aa5f341bba97fdf3f86ac37178_r.png) 
图36

![](/uploads/kunlundb/images/m_c4ed5375a31c1ae8f5a85925a76e1896_r.png) 
图37

#### 2.1.3 备份存储目标管理
备份存储目标管理是对备份集群做准备工作的，因为备份集群时，得有备份的存储目标才能成功备份。目前目标类型只有一种，为HDFS。
新增备份存储目标
在页面中点击新增按钮，输入目标名称；选择目标类型，目前只有一种类型，HDFS，后续会增加；输入IP地址和端口号，点击确认即可新增备份存储目标，点击确认后，接口同步返回。如图38，图39所示

![](/uploads/kunlundb/images/m_692c286d559bbafa05bc1761633ad448_r.png) 
图38

![](/uploads/kunlundb/images/m_dafc2c8038af6c9e76a6b7a571e8eae3_r.png) 
图39

###### 编辑备份存储目标
编辑操作是对已经存在的存储目标进行更新操作，编辑时名称不可编辑，其他均可编辑。如图40，图41所示。

![](/uploads/kunlundb/images/m_955b7bdb241861ad5747267609dfb36e_r.png) 
图40

![](/uploads/kunlundb/images/m_8dbae2f2aabc5bf29fb3e38692f698ef_r.png) 
图41

###### 删除备份存储目标

通过输入目标名称搜索相应的数据，点击右边的删除按钮即可对该存储目标进行删除。如图42，图43所示
注）：删除操作将永久删除，请谨慎操作。

![](/uploads/kunlundb/images/m_96a9ac65b8bf5c96d938c5232cf8dc5d_r.png) 
图42

![](/uploads/kunlundb/images/m_da71b4d097dbd6c693a6a50dbe56bff9_r.png) 
图43

### 2.2 操作记录
操作记录主要是用来查看调用后台接口的执行情况。如果状态going是正在执行话没执行完成；如果状态是done表明执行完成，并且执行成功了；如果状态是failed表示执行失败了。如图44所示。点击蓝色查看按钮，还可以查看具体新增集群的详情，如图45所示。

![](/uploads/kunlundb/images/m_bb1739c638808aae374403a3e82e9069_r.png) 
图44

![](/uploads/kunlundb/images/m_b2a7d53e224421047539349a0d368694_r.png) 
图45


## END