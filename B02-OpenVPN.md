# 1. Create EC2 Instance and Install Docker

## 1-A. Ansible

### 1-A1. Create OpenVPN

> OpenVPN EC2 인스턴스를 생성하고 Docker를 설치한다.

```bash
# create ec2 instance
$ ansible-playbook -i inventories/platform/ -e zone=a openvpn-create.yml

# setup docker environment
$ ansible-playbook -i inventories/platform/ -e zone=a openvpn-docker.yml
```

### 1-A2. Remove OpenVPN

> OpenVPN을 제거한다.

```bash
$ ansible-playbook -i inventories/platform/ -e zone=a openvpn-remove.yml
```

---

## 1-B. Manual

```bash
$
```

---

# 2. Install and Setup OpenVPN with Docker

## 2-A. Install and Run OpenVPN

참고: [Docker로 OpenVPN 쉽게 설치하기](https://rampart81.github.io/post/openvpn_aws/)

* **Connect to openvpn server via ssh**

```bash
$ ssh -i inventories/platform/files/platform.pem ubuntu@{openvpn_public_ip}
```

* **Set system environments**

```bash
$ sudo vi /etc/environment
...
OVPN_DATA="/home/ubuntu/openvpn/"

$ source /etc/environment
$ echo $OVPN_DATA
```

* **Set openvpn environment**

```bash
$ docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn:2.4 ovpn_genconfig -u udp://{public_hostname}
$ docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn:2.4 ovpn_initpki
...
Enter PEM pass phrase: ********
Verifying - Enter PEM pass phrase: ********
...
Common Name (eg: your user, host, or server name) [Easy-RSA CA]: ↵
...
Enter pass phrase for /etc/openvpn/pki/private/ca.key: ********
...
Enter pass phrase for /etc/openvpn/pki/private/ca.key: ********
```

* **Modify server configuration for client**

> **block-outside-dns** 옵션을 비활성화 하고, 라우팅 경로를 VPC 범위로 제한한다.
> **10.0.0.0/16**(_10.0.0.0 255.255.0.0_)은 **샘플 VPC**의 **CIDR** 값이다.
> 아래의 **route** 값은 자신의 **VPC CIDR** 값에 맞추어 설정하도록 한다.

```bash
$ sudo vi /home/ubuntu/openvpn/openvpn.conf

...
# disable below option for MacOS X and Tunnelblick
#push "block-outside-dns"

...
# append below option
push "route 10.0.0.0 255.255.0.0"
```

* **Run openvpn with docker**

```bash
$ docker run -v $OVPN_DATA:/etc/openvpn -d -p 1194:1194/udp --cap-add=NET_ADMIN --name openvpn kylemanna/openvpn:2.4
```

* **Create client setting file**

```bash
$ docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn:2.4 easyrsa build-client-full pj nopass
...
Enter pass phrase for /etc/openvpn/pki/private/ca.key: ********

$ docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn:2.4 ovpn_getclient pj > pj.ovpn
```

## 2-B. Install and Run Client

### 2-B1. MaxOS X

* **Download OpenVPN client configuation**

> OpenVPN 서버에서 클라이언트 설정 파일을 다운로드 받는다.

```bash
scp -i inventories/{role}/files/{ssh_key} ubuntu@{openvpn_public_ip}:/home/ubuntu/{name}.ovpn ~/Downloads/{name}.ovpn
```

* **Download and run client application for MacOS X**

> 아래의 프로그램을 설치하고 다운로드 받은 클라이언트 설정 파일을 프로그램에 적용한다.

Tunnelblick ([Download](https://tunnelblick.net/))

* **before connect**

```text
$ netstat -nr -f inet
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
default            192.168.0.1        UGSc           21        5     en0
127                127.0.0.1          UCS             0        0     lo0
127.0.0.1          127.0.0.1          UH              3  5444443     lo0
169.254            link#5             UCS             0        0     en0
192.168.0          link#5             UCS             0        0     en0
192.168.0.1/32     link#5             UCS             1        0     en0
192.168.0.1        90:9f:33:4a:79:7e  UHLWIir        21     2627     en0   1163
192.168.0.111/32   link#5             UCS             1        0     en0
192.168.0.111      78:4f:43:60:7f:72  UHLWI           0        1     lo0
224.0.0/4          link#5             UmCS            2        0     en0
224.0.0.251        1:0:5e:0:0:fb      UHmLWI          0        0     en0
239.255.255.250    1:0:5e:7f:ff:fa    UHmLWI          0      372     en0
255.255.255.255/32 link#5             UCS             0        0     en0
```

* **after connected**

```text
$ netstat -nr -f inet
Routing tables

Internet:
Destination        Gateway            Flags        Refs      Use   Netif Expire
default            192.168.21.1       UGSc           39        3     en0
10                 192.168.255.5      UGSc            1        0   utun3
127                127.0.0.1          UCS             0        0     lo0
127.0.0.1          127.0.0.1          UH              4  5464157     lo0
169.254            link#5             UCS             0        0     en0
192.168.21         link#5             UCS             1        0     en0
192.168.21.1/32    link#5             UCS             1        0     en0
192.168.21.1       0:9:f:9:0:d        UHLWIir        41       61     en0   1191
192.168.21.64/32   link#5             UCS             0        0     en0
192.168.21.255     ff:ff:ff:ff:ff:ff  UHLWbI          0        1     en0
192.168.255.1/32   192.168.255.5      UGSc            0        0   utun3
192.168.255.5      192.168.255.6      UH              3        0   utun3
224.0.0/4          link#5             UmCS            2        0     en0
224.0.0.251        1:0:5e:0:0:fb      UHmLWI          0        0     en0
239.255.255.250    1:0:5e:7f:ff:fa    UHmLWI          0       12     en0
255.255.255.255/32 link#5             UCS             0        0     en0
```

### 2-B2 OpenVPN on Ubuntu

- Download .ovpn file you generated on your EC2 instance
  + `scp -i ~/.ssh/mykey.pem ubuntu@1.2.3.4:me.ovpn .`

- install openvpn plugin for NetworkManager
  + `sudo apt install network-manager-openvpn network-manager-openvpn-gnome`

- 접속하기
  + 수동 `sudo openvpn --config /path/to/file.ovpn`
  + 자동 Network Manager GUI 이용
    + Config -> Network -> VPN "+" 누르고
    + "Import a saved VPN configuration" 선택
    + 다운로드 받은 `.ovpn` 파일 지정
    + 잗오적으로 `.crt`, `.key` 등 파일이 생성됩니다

- Check routing table after VPN connected
tunnel (`tun0`) 생성된 것을 확인하다:
```
# ip route
0.0.0.0/1 via 192.168.255.5 dev tun0
default via 192.168.26.1 dev enp6s0 proto static metric 100
default via 172.16.64.1 dev wlp7s0 proto dhcp metric 600
10.0.0.0/16 via 192.168.255.5 dev tun0
```


### VPN 연결 check validation

> OpenVPN 환경 설정이 성공하면 Private IP를 이용하여 서버에 SSH로 연결이 가능해진다.

```bash
$ ssh -i inventories/{role}/files/{ssh_key} ubuntu@{openvpn_private_ip}
```
