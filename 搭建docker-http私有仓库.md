### 搭建docker http私有仓库

##### 注意事项
```
系统：centos7
```
##### 下载镜像仓库镜像
```
docker pull registry
```
##### 启动镜像仓库
 无密码的启动方式
```
docker run --name my_registry -d -p 5000:5000 --restart=always \
-v /opt/docker/registry/docker/registry/:/var/lib/registry \
registry
```
 有密码的启动方式
```
# 生成用户名密码文件（用户名 username，密码 password，需要自行替换）
docker run --entrypoint htpasswd registry -Bbn username password  >> /opt/docker/registry/config/htpasswd 

# 创建容器
docker run -d -p 5000:5000 --restart=always --name=my_registry\
-v /opt/docker/registry/config/:/auth/ \
-e "REGISTRY_AUTH=htpasswd" \ 
-e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
-e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
-v /opt/docker/registry/docker/registry/:/var/lib/registry/ \
registry  
```
##### 修改配置文件开启http支持，默认是开启https
##### 修改 docker.service  (仓库所在机器配置即可)
```
# 查找docker.service位置
find / -name docker.service

# 查找结果
/sys/fs/cgroup/cpu,cpuacct/system.slice/docker.service
/sys/fs/cgroup/memory/system.slice/docker.service
/sys/fs/cgroup/devices/system.slice/docker.service
/sys/fs/cgroup/pids/system.slice/docker.service
/sys/fs/cgroup/blkio/system.slice/docker.service
/sys/fs/cgroup/systemd/system.slice/docker.service
/etc/systemd/system/multi-user.target.wants/docker.service
/usr/lib/systemd/system/docker.service

# 打开docker.service
# 注意：不一样的docker版本service位置可能不同，一般都在 /etc 目录下
vi /etc/systemd/system/multi-user.target.wants/docker.service

# 在[service]的末尾加上如下配置
other_args="--exec-driver=lxc --selinux-enabled --insecure-registry ipaddr:5000"
DOCKER_CERT_PATH=/etc/docker

# ipaddr 是docker仓库所在机器的IP地址，需要自行更换
# 说明 :　--insecure-registry ipaddr:5000，表示开启5000端口的非安全模式，也就是http模式

```

##### 修改 daemon.json   (需要访问私有仓库的机器都需要配置)

```
# 打开配置文件
vi /etc/docker/daemon.json

# 在文档顶端添加下面内容
{
    "insecure-registries": ["ipaddr:5000"]
}

# ipaddr 是docker仓库所在机器的ip地址，需要自行更换

```

##### 开始使用

```
# 有用户密码验证的
docker login 192.168.238.104:5000
Username: username
Password: password
Login Succeeded

# 镜像打标签
docker tag hello:1.0 192.168.238.104:5000/hello:1.0
# 推送镜像
docker push 192.168.238.104:5000/hello:1.0
# 拉取镜像
docker pull 192.168.238.104:5000/hello:1.0
```
