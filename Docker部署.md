# Docker部署



## 00X010 Redhat/Centos

### 00X011 YUM部署

```bash
# remove the old version of the docker
sudo yum remove docker \
                docker-client \
                docker-client-latest \
                docker-common \
                docker-latest \
                docker-latest-logrotate \
                docker-logrotate  \
                docker-selinux 	\
                docker-engine-selinux   \
                docker-engine
            
# remove all docker data 
sudo rm -rf /var/lib/docker

# install the utils 
sudo yum install -y yum-utils 	\
  					device-mapper-persistent-data \
  					lvm2
# add the ali repository
curl -l http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -o /etc/yum.repos.d/docker-ce.repo

# make cache
sudo yum makecache fast

# install the latest stable version of docker
sudo yum install -y docker-ce

# add base daemon
cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"]
  "max-concurrent-downloads": 10,
  "log-driver": "json-file",
  "log-level": "warn",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
    },
  "data-root": "/var/lib/docker",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF

# start deamon and enable auto start when power on
sudo systemctl start docker
sudo systemctl enable docker

# add current user to docker group
sudo groupadd docker
sudo gpasswd -a ${USER} docker
sudo systemctl restart docker

# check the version
docker -v
```



查看版本,可部署指定版本

```bash
sudo yum list docker-ce --showduplicates | sort -r
docker-ce.x86_64            3:19.03.9-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.8-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.8-3.el7                    @docker-ce-stable
docker-ce.x86_64            3:19.03.7-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.6-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.5-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.4-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.3-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.2-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.1-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:19.03.0-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:18.09.9-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:18.09.8-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:18.09.7-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:18.09.6-3.el7                    docker-ce-stable 
docker-ce.x86_64            3:18.09.5-3.el7                    docker-ce-stable 
...
```

### 00X011 RPM包部署

适合在没有网络的时候的情况下

官方地址涵盖所有CentOS版本的docker
https://download.docker.com/linux/centos/7/x86_64/stable/Packages/

docker-ce-18.09.0-3.el7.x86_64.rpm

```bash
# install
sudo yum install -y docker-ce-18.09.0-3.el7.x86_64.rpm

# add base daemon
sudo cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"]
  "max-concurrent-downloads": 10,
  "log-driver": "json-file",
  "log-level": "warn",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
    },
  "data-root": "/var/lib/docker",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF

# start deamon and enable auto start when power on
sudo systemctl start docker
sudo systemctl enable docker

# add current user to docker group
sudo groupadd docker
sudo gpasswd -a ${USER} docker
sudo systemctl restart docker

# check the version
docker -v
```

ps:

> 通过rpm部署,需要考虑到当前服务器系统的依赖是否满足。推荐稍微低点的版本，不然在没有网络的服务器上安装依赖很麻烦

### 00X012 二进制部署

适合在没有网络且系统补丁较为老旧和依赖难以解决的情况下

官方地址涵盖所有版本的docker

https://download.docker.com/linux/static/stable/x86_64/

```bash
# download docker-ce
sudo wget https://download.docker.com/linux/static/stable/x86_64/docker-19.03.5.tgz
sudo tar -xf docker-19.03.5.tgz
sudo chmod +x docker/*
sudo cp docker/* /usr/bin/


# add docker.service
sudo cat >> /etc/systemd/system/docker.service <<EOF
[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network-online.target firewalld.service
Wants=network-online.target
 
[Service]
Type=notify
# the default is not to use systemd for cgroups because the delegate issues still
# exists and systemd currently does not support the cgroup feature set required
# for containers run by docker
ExecStart=/usr/bin/dockerd
ExecReload=/bin/kill -s HUP $MAINPID
# Having non-zero Limit*s causes performance problems due to accounting overhead
# in the kernel. We recommend using cgroups to do container-local accounting.
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity
# Uncomment TasksMax if your systemd version supports it.
# Only systemd 226 and above support this version.
#TasksMax=infinity
TimeoutStartSec=0
# set delegate yes so that systemd does not reset the cgroups of docker containers
Delegate=yes
# kill only the docker process, not all processes in the cgroup
KillMode=process
# restart the docker process if it exits prematurely
Restart=on-failure
StartLimitBurst=3
StartLimitInterval=60s
 
[Install]
WantedBy=multi-user.target
EOF

# add the execute permissions
sudo chmod +x /etc/systemd/system/docker.service

# reload daemon
sudo systemctl daemon-reload

# add base daemon
sudo cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"]
  "max-concurrent-downloads": 10,
  "log-driver": "json-file",
  "log-level": "warn",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
    },
  "data-root": "/var/lib/docker",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF

# start deamon and enable auto start when power on
sudo systemctl start docker
sudo systemctl enable docker

# add current user to docker group
sudo groupadd docker
sudo gpasswd -a ${USER} docker
sudo systemctl restart docker

# check the version
docker -v
```



## 00X020 Ubuntu/Debian

### 00X021 APT部署

```bash
# remove the old version of the docker
sudo apt-get remove docker \
					docker-engine \
					docker.io \
					containerd \
					runc

# update apt index
sudo apt-get update

# install the utils 
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg2 \
    software-properties-common

# add GPG key
sudo curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

# add the ali repository
sudo add-apt-repository \
   "deb [arch=amd64] https://mirrors.aliyun.com/docker-ce/linux/debian \
   $(lsb_release -cs) \
   stable"
   
# install docker-ce
sudo apt-get install docker-ce

# add base daemon
cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"]
  "max-concurrent-downloads": 10,
  "log-driver": "json-file",
  "log-level": "warn",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
    },
  "data-root": "/var/lib/docker",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF

# start deamon and enable auto start when power on
sudo systemctl start docker
sudo systemctl enable docker

# add current user to docker group
sudo groupadd docker
sudo gpasswd -a ${USER} docker
sudo systemctl restart docker

# check the version
docker -v
```

查看版本,可部署指定版本

```bash
sudo apt-cache madison docker-ce
```

