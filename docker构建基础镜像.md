#### 准备工作
##### 环境

* centos7系统
* 已安装docker、wget
##### 镜像环境规划

* centos7
* jdk1.8
* maven3
* git

##### jdk1.8 下载
jdk1.8下载地址：http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
```
# 创建工作目录
[root@worker1 base-img]# mkdir -p /root/test/base-img && cd /root/test/base-img
[root@worker1 base-img]# ls
jdk-8u191-linux-x64.tar.gz
[root@worker1 base-img]# tar -zxvf jdk-8u191-linux-x64.tar.gz
...
# 确定解压之后的bin路径，为Dockerfile做准备
[root@worker1 base-img]# ls
jdk1.8.0_191  jdk-8u191-linux-x64.tar.gz
[root@worker1 base-img]# cd jdk1.8.0_191/
```
##### maven3.6.0 下载
maven3.6.0下载地址：http://maven.apache.org/download.cgi
```
cd /root/test/base-img 
# 下载
wget http://mirrors.tuna.tsinghua.edu.cn/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.tar.gz
# 解压
tar -zxvf apache-maven-3.6.0-bin.tar.gz
```
##### git 下载
git下载地址：https://www.git-scm.com/download/linux
```
由于git官网不支持 Redhit 系列 Linux系统下载tar.gz的压缩包，这里采用Dockerfile里进行yum安装。
（这种方式受限于网络，有待优化）
```

##### 删除无用文件
```
# 这里删除jdk和maven的压缩包，节省空间，空间充足可忽略。
rm -f /root/test/base-img/*.tar.gz
```


#### 编写Dockerfile
```
# 指定操作的镜像（这里使用的是私有库中的centos镜像）
FROM 192.168.238.104:5000/centos
# 也可以使用公有仓库的镜像
# FROM centos

# 维护者信息
MAINTAINER caosong

# 执行命令：创建目录
RUN mkdir -p /opt/tools/jdk/
RUN mkdir -p /opt/tools/maven/

# 安装git（待优化）
RUN yum -y install git

# 将jdk1.8.0_191添加到镜像centos的/opt/tools/jdk/jdk_1.8/目录下
# 注意此处会把文件夹 jdk1.8.0_191 的名字改成 jdk_1.8，而不是复制到 jdk_1.8 目录下。下面同理
COPY jdk1.8.0_191/ /opt/tools/jdk/jdk_1.8/
# 将apache-maven-3.6.0添加到镜像centos的/opt/tools/maven/maven_3.6.0/目录下
COPY apache-maven-3.6.0/ /opt/tools/maven/maven_3.6.0/

# 添加环境变量
ENV JAVA_HOME /opt/tools/jdk/jdk_1.8
ENV MAVEN_HOME /opt/tools/maven/maven_3.6.0
##############这是一行#############
ENV PATH $PATH:$JAVA_HOME/bin:$MAVEN_HOME/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
##############此行结束#############
```
#### 构建镜像
```
cd /root/test/base-img 
docker build -t base-env:1.0 .
```
