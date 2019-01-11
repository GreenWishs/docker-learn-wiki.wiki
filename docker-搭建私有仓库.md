## docker 搭建私有仓库
文档参考：https://github.com/forteach/education/wiki/docker-%E7%A7%81%E6%9C%89%E4%BB%93%E5%BA%93
### 注意事项
系统：centos7
### 下载镜像
`docker pull registry`
### 启动镜像
`docker run --name my_registry -d -p 5000:5000 --restart=always -v /home/yy/d/myregistry:/var/lib/registry registry
`
### 修改配置文件开启http支持，默认是开启https
服务端：
----------------------------------------
查找docker.service位置
`
find / -name docker.service
`
查找结果
`
/sys/fs/cgroup/cpu,cpuacct/system.slice/docker.service
/sys/fs/cgroup/memory/system.slice/docker.service
/sys/fs/cgroup/devices/system.slice/docker.service
/sys/fs/cgroup/pids/system.slice/docker.service
/sys/fs/cgroup/blkio/system.slice/docker.service
/sys/fs/cgroup/systemd/system.slice/docker.service
/etc/systemd/system/multi-user.target.wants/docker.service
/usr/lib/systemd/system/docker.service
`

打开配置文件
`
vi /etc/systemd/system/multi-user.target.wants/docker.service
`

修改该配置文件，在[service]的末尾加上如下配置
`
other_args="--exec-driver=lxc --selinux-enabled --insecure-registry [本机ip地址，没有方框]:5000"
DOCKER_CERT_PATH=/etc/docker
# 说明　--insecure-registry 100.90.61.14:5000，表示开启5000端口的非安全模式，也就是http模式
`
----------------------------------------
服务端和客户端均需要的操作：
打开配置文件
`
vi /etc/docker/daemon.json
`
在文档顶端添加下面内容
`
{
    "insecure-registries": ["（docker 仓库所在服务器ip，即服务端ip，没有括号）:5000"]
}
`

