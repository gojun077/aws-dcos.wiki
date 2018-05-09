# A. Ansible

## A-1. Create VPC Environment

> VPC 환경을 자동으로 구성한다.
> VPC와 Subnet, Internet Gateway, NAT, Routing Table, Security Group 등이 구성된다.
> 결과값(ID 등)들은 **[[B00 Preflight | B00-Preflight]]** 페이지에서 소개한 **aws.ini** 파일에 자동 업데이트 된다.
> **aws.ini**에 업데이트 된 값들은 이후의 모든 작업들에서 참조된다.

```bash
$ ansible-playbook -i inventories/platform/ vpc-create.yml
```

## A-3. Remove VPC Environment

> 지금까지 구성된 VPC 환경을 제거하고 싶다면, 아래의 명령으로 가능하다.
> 다만, VPC 환경 생성 이후 만들어진 EC2 인스턴스를 비롯하여
> 네트워크 환경에 종속적인 모든 구성들이 먼저 해제되어 있어야 한다.

```bash
$ ansible-playbook -i inventories/platform/ vpc-remove.yml
```

---

# B. Manual
