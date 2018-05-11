# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-dcos-bootstrap.yml

# install DC/OS bootstrap
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-bootstrap.yml
```

---

# B. Manual

## B-1. AWS EC2 Configurations

> 1. AMI 선택 (Choose AMI)
>     * AWS Marketplace
>     * CentOS 7 (x86_64) - with Updates HVM
> 2. 인스턴스 유형 선택 (Choose Instance Type)
>     * m5.large
> 3. 인스턴스 구성 (Configure Instance)
>     * Number of instances: 1
>     * Network: {{ vpc }}
>     * Subnet: {{ mgmt subnet }}
>     * Auto-assign Public IP: Enable
>     * Network interfaces
>       * Primary IP: 10.0.0.249
> 4. 스토리지 추가 (Add Storage)
>     * Size: 8 (GiB)
>     * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-{{ zone }}-dcos-bootstrap
>     * organization: {{ organization }}
>     * owner: {{ owner }}
> 6. 보안그룹 구성 (Configure Security Group)
>     * Select an existing security group
>       * {{ public security group }}
> 7. 검토 (Review)
>     * press **Launch**
>
> Select a key pair
>   * Choose an existing key pair
>     * {{ key name }}
>   * press Launch Instance

## B-2. Install DC/OS Bootstrap server

### copy ssh key to bootstrap server

```bash
# on local computer
$ scp -i files/platform.pem files/platform.pem centos@10.0.0.249:/tmp/platform.pem
```

### [[install docker | C00-Common#1-install-docker]]

### install telegraf

### make bootstrap environments

```bash
# create working directory
$ sudo mkdir -p /home/centos/dcos/bootstrap/genconf

# copy ssh key
$ mv /tmp/platform.pem /home/centos/dcos/bootstrap/genconf/ssh_key

# make ip-detect for aws
$ tee /home/centos/dcos/bootstrap/genconf/ip-detect <<-EOF
#!/bin/sh
# Example ip-detect script using an external authority
# Uses the AWS Metadata Service to get the node's internal
# ipv4 address
curl -fsSL http://169.254.169.254/latest/meta-data/local-ipv4
EOF

# create config.yaml
$ tee /home/centos/dcos/bootstrap/genconf/config.yaml <<-EOF
bootstrap_url: http://10.0.0.249
cluster_name: {{ DC/OS cluster name }}
exhibitor_storage_backend: static
master_discovery: static
master_list:
- 10.0.0.250
- 10.0.0.251
- 10.0.0.252
- 10.0.0.253
- 10.0.0.254
oauth_enabled: 'false'
process_timeout: 120
resolvers:
- 8.8.4.4
- 8.8.8.8
- 10.0.0.2
ssh_user: centos
EOF

# download generation script
$ cd /home/centos/dcos/bootstrap
$ curl -OL https://downloads.dcos.io/dcos/stable/1.11.1/dcos_generate_config.sh
$ sudo bash dcos_generate_config.sh --genconf

# make file for health check
$ tee /home/centos/dcos/bootstrap/genconf/serve/health <<-EOF
OK
EOF

# run nginx server
$ docker run -d -p 80:80 --name dcos.nginx -v /home/centos/dcos/bootstrap/genconf/serve:/usr/share/nginx/html:ro nginx
$ curl http://bootstrap.dcos.in/health
OK
```
