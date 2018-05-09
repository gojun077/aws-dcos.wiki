네트워크 환경을 만들기에 앞서 아래와 같은 경로와 이름으로 INI 파일을 하나 만든다.

**... ansible/inventories/platform/files/aws.ini**

파일의 내용은 아래와 같다.
AWS에 VPC 환경과 EC2 인스턴스들을 만들수 있는 권한이 있는 AMI에 대한 키를 입력한다.
해당 파일은 `.gitignore`에 의해 commit이 되지 않는다.
비어있는 카테고리들은 이후 작업들을 통해서 자동으로 채워지게 된다.

```ini
[credential]
access_key = ********
secret_key = ********

[network]

[subnets]

[security_groups]

[openvpn]

```

EC2에 SSH로 접근하기 위한 키를 설정한다.

```bash
$ cp ~/path/to/key.pem ... ansible/inventories/platform/files/platform.pem
```
