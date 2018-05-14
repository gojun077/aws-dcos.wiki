# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-kafka.yml

# install DC/OS master
$ ansible-playbook -i inventories/platform/ -e zone=a install-kafka.yml
```

---

# B. Manual

## B-1. AWS EC2 Configurations

> 1. AMI 선택 (Choose AMI)
>     * AWS Marketplace
>     * CentOS 7 (x86_64) - with Updates HVM
> 2. 인스턴스 유형 선택 (Choose Instance Type)
>     * r4.xlarge
> 3. 인스턴스 구성 (Configure Instance)
>     * Number of instances: 1
>     * Network: {vpc}
>     * Subnet: {private subnet}
>     * Network interfaces
>       * Primary IP: {private ip address}
>     * EBS-optimized instance: yes
> 4. 스토리지 추가 (Add Storage)
>     * Root
>       * Device: /dev/sda1
>       * Size: 8 (GiB)
>       * Volume Type: GP2
>       * Delete on Termination: yes
>     * EBS
>       * Device: /dev/sdb
>       * Size: 1024 (GiB)
>       * Volume Type: ST1
>       * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-{zone}-kafka
>     * organization: {organization}
>     * owner: {owner}
> 6. 보안그룹 구성 (Configure Security Group)
>     * Select an existing security group
>       * {private security group}
> 7. 검토 (Review)
>     * press **Launch**
>
> Select a key pair
>   * Choose an existing key pair
>     * {{ key name }}
>   * press Launch Instance

## B-?. Create Topics

```bash
# create topic named telegraf-system-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic telegraf-system-v1 --zookeeper {zookeeper address}:2181/kafka/default

# create topic named telegraf-infra-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic telegraf-infra-v1 --zookeeper {zookeeper address}:2181/kafka/default

# create topic named filebeat-dcos-v1
$ kafka-topics.sh --create --partitions 2 --replication-factor 3 --topic filebeat-dcos-v1 --zookeeper {zookeeper address}:2181/kafka/default
```
