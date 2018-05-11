* [[ 1. Install Docker | C00-Common#1-install-docker]]
  * [[ 1-A. Ansible | C00-Common#1-a-ansible ]]
  * [[ 1-B. Manual | C00-Common#1-b-manual ]]
* [[ 2. INSTALL | C00-Common#2-]]

---

# 1. Install Docker
이 repo 대다수의 플레이북에서 아래 것이 호출된다
## 1-A. Ansible

[dcos/roles/common/tasks/install-docker.yml](https://github.com/gojun077/aws-dcos/blob/master/ansible/roles/common/tasks/install-docker.yml)

## 1-B. Manual

```bash
# create block device
$ sudo fallocate -l {{ size }}GiB /mnt/docker.disk.image
$ sudo mkfs.ext4 -F /mnt/docker.disk.image
$ sudo mkdir -p /var/lib/docker
$ sudo vi /etc/fstab
...
/mnt/docker.disk.image    /var/lib/docker    ext4    defaults    1 2

# install docker
$ sudo yum install -y https://download.docker.com/linux/centos/7/x86_64/stable/Packages/docker-ce-18.03.0.ce-1.el7.centos.x86_64.rpm

# make using overlay2
$ sudo tee /etc/docker/daemon.json << 'EOF'
{
  "storage-driver": "overlay2"
}
EOF

# start docker
$ sudo systemctl enable docker
$ sudo systemctl start docker

# make usable docker command without sudo
$ sudo usermod -aG docker centos
```

---

# 2. Manual Install
