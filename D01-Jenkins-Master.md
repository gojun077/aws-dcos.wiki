# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-dcos-jenkins-master.yml

# install jenkins master
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-jenkins-master.yml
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
>     * Auto-assign Public IP: Disable
>     * Network interfaces
>       * Primary IP: 10.0.0.10
> 4. 스토리지 추가 (Add Storage)
>     * Root
>       * Device: /dev/sda1
>       * Size: 80 (GiB)
>       * Volume Type: GP2
>       * Delete on Termination: yes
>     * EBS
>       * Device: /dev/sdb
>       * Size: 64 (GiB)
>       * Volume Type: GP2
>       * Delete on Termination: yes
> 5. 태그 추가 (Add Tags)
>     * Name: ec2-{{ zone }}-dcos-jenkins-master
>     * organization: {{ organization }}
>     * owner: {{ owner }}
> 6. 보안그룹 구성 (Configure Security Group)
>     * Select an existing security group
>       * {{ private security group }}
> 7. 검토 (Review)
>     * press **Launch**
>
> Select a key pair
>   * Choose an existing key pair
>     * {{ key name }}
>   * press Launch Instance

## B-2. Install
