在安装完kunlun cluster后，我们就可以对其进行操作了。

由于kunlun cluster的计算节点是用的Postgresql，所以可以连接kunlun cluster的方法，也可以用来连接Postgresql。

**该篇文章主要是讲解如何在linux上使用Python和c#对kunlun cluster（Postgresql）进行连接访问。**

> _微软在今年年初宣布再次拥抱linux，但是国内的答主几乎都是在linux上用的mono来编写c#,也因此我当初在内网找了好久答案，所以为了避免还有需要的伙伴不再继续踩我踩过的坑，该文章会优先讲解在linux进行.net core安装以及c#连接kunlun cluster。_



**如何使用c#连接kunlun cluster(Postgresql)**

> 其它linux发行版可以参考  https://docs.microsoft.com/zh-cn/dotnet/core/install/linux


以下内容以ubuntu为示例

1.使用wget在微软官网上拉对应的软件包及安装

       wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb

![](http://www.zettadb.com/sites/default/files/inline-images/%E6%8B%89%E5%8C%85.png)


2.安装软件包

       sudo dpkg -i packages-microsoft-prod.deb

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%AE%89%E8%A3%85%E8%BD%AF%E4%BB%B6%E5%8C%85.png)


3.安装.net sdk

       1)检查已安装的软件包是否有可用的更新

       sudo apt update

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%AE%89%E8%A3%85dotnet.png)

       2)安装apt-transport-https使ubuntu支持https

       sudo apt install apt-transport-https

![](http://www.zettadb.com/sites/default/files/inline-images/netsdk.png)


4.安装dotnet-runtime

       1)检查已安装的软件包是否有可用的更新

       sudo apt update

 

       2)安装dotnet-runtime

       sudo apt install dotnet-runtime-3.1

              -- sudo apt install dotnet-runtime-2.1(2.1版本，可以选择安装)

![](http://www.zettadb.com/sites/default/files/inline-images/dotnet-runtime.png)


5.验证是否安装成功

       dotnet --version

       出现以下打印则安装成功

![](http://www.zettadb.com/sites/default/files/inline-images/version%E3%80%81.png)


6.这个时候可以试着运行下hello world

       1)新建一个文件夹，最好以项目名称为命名，例如：hello

       mkdir hello

       2)进入该文件夹创建一个控制台程序,默认c#

       dotnet new console

![](http://www.zettadb.com/sites/default/files/inline-images/%E6%9E%84%E5%BB%BA%E7%9B%AE%E5%BD%95.png)

       3)编写c#文件

       nano Program.cs 或者 vi Program.cs

       4)运行c#(要在c#根目录下)

       dotnet run

![](http://www.zettadb.com/sites/default/files/inline-images/%E8%BF%90%E8%A1%8Chello.png)


7.想要使用c#连接kunlun cluster(Postgresql)，需要用到Npgsql库

       1)新建一个目录(以项目名称命名)，新建一个控制台程序

       2)进入到项目目录下安装Npgsql

       dotnet add package Npgsql

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%AE%89%E8%A3%85Npgsql.png)


8.使用Npgsql连接kunlun cluster

       1)使用Npgsql库

![](http://www.zettadb.com/sites/default/files/inline-images/%E4%BD%BF%E7%94%A8Npgsql.png)

       2)连接kunlun cluster(Postgresql)

![](http://www.zettadb.com/sites/default/files/inline-images/%E8%BF%9E%E6%8E%A5kunlun.png)

> 也可以使用连接池的方式连接，这里就不展示了 
       3)对数据库进行增操作，再给一个成功的结果

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%A2%9E%E6%93%8D%E4%BD%9C.png)

       4)运行c#

![](http://www.zettadb.com/sites/default/files/inline-images/%E8%BF%90%E8%A1%8C%E5%A2%9E%E6%93%8D%E4%BD%9C.png)

       5)在数据库查看结果

              运行前


![](http://www.zettadb.com/sites/default/files/inline-images/%E6%9C%89%E6%84%8F%E6%80%9D%E8%BF%90%E8%A1%8C%E5%89%8D.png)



              运行后

![](http://www.zettadb.com/sites/default/files/inline-images/%E5%A2%9E%E8%BF%90%E8%A1%8C%E5%90%8E.png)

> _增加成功！_ 


9.简单运行增删改查操作，可以参考以下写法，非唯一写法：

![](http://www.zettadb.com/sites/default/files/inline-images/%E7%AE%80%E5%8D%95ddl%E4%B8%8B.png)

运行结果：

![](http://www.zettadb.com/sites/default/files/inline-images/1.png)

build:

       dotnet publish -r win10-x64
       dotnet publish -r linux-x64
       run:
       ./dotnet_file.exe