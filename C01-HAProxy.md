# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-haproxy.yml

# install haproxy for DC/OS environments
$ ansible-playbook -i inventories/platform/ -e zone=a install-haproxy.yml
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
>     * Subnet: {{ public subnet }}
>     * Auto-assign Public IP: Enable
>     * Network interfaces
>       * Primary IP: {{ private ip address }}
> 4. 스토리지 추가 (Add Storage)
>     * Size: 8 (GiB)
>     * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-{{ zone }}-haproxy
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

## B-2. Install HAProxy

### [[install docker | B00-Common#1-install-docker]]

### install telegraf

### haproxy log aggregation

### set haproxy configuration

### run haproxy

```bash
$ docker run -d \
             -v /etc/haproxy:/usr/local/etc/haproxy:ro \
             -v /dev/log:/dev/log \
             --name haproxy \
             --network host \
             --restart always \
             haproxy:1.8.8
```

### set rsyslog and logrotate

```bash
$ sudo tee /etc/rsyslog.d/haproxy <<-EOF
local0.=info     /var/log/haproxy/access.log
local1.notice    /var/log/haproxy/status.log
EOF

$ sudo tee /etc/logrotate.d/ <<-EOF
/var/log/haproxy/access.log
/var/log/haproxy/status.log {
  daily
  missingok
  nocompress
  notifempty
  rotate 3
  sharedscripts
  postrotate
    /usr/bin/systemctl restart rsyslog > /dev/null 2>&1 || true
  endscript
}
EOF

$ sudo systemctl restart rsyslog
```

## B-3. reload haproxy

```bash
# check validation
$ docker run -t \                                                                             
             -v /etc/haproxy:/usr/local/etc/haproxy:ro \                                      
             -v /dev/log:/dev/log \                                                           
             --name haproxy-check \                                                           
             --rm \                                                                           
             haproxy:1.8.8 \                                                                  
             haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg

# reload haproxy
$ docker kill -s HUP haproxy
```
