* [[ 1. InfluxDB | C06-Metric-Aggregation#1-influxdb]]
  * [[ 1-A. Ansible | C06-Metric-Aggregation#1-a-ansible]]
  * [[ 1-B. Manual | C06-Metric-Aggregation#1-b-manual]]
  * [[ 1-C. Create Database and User | C06-Metric-Aggregation#1-c-create-database-and-user]]
* [[ 2. Grafana | C06-Metric-Aggregation#2-grafana]]
  * [[ 2-A. Ansible | C06-Metric-Aggregation#2-a-ansible]]
  * [[ 2-B. Manual | C06-Metric-Aggregation#2-b-manual]]
* [[ 3. Telegraf Kafka Consumer | C06-Metric-Aggregation#3-telegraf-kafka-consumer]]
  * [[ 3-A. Ansible | C06-Metric-Aggregation#3-a-ansible]]
  * [[ 3-B. Manual | C06-Metric-Aggregation#3-b-manual]]

---

# 1. InfluxDB

## 1-A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-dcos-influxdb.yml

# install influxdb on DC/OS agent
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-influxdb.yml
```

## 1-B. Manual

```bash
$
```

## 1-C. Create Database and User

```bash
# create database and users manually
$ docker run --rm -it influxdb:1.5.2 influx -host <hostname>
OR
$ docker exec -it <container name> /bin/bash
$ influx
>
> CREATE DATABASE telegraf_system_v1
> USE telegraf_system_v1
> CREATE USER telegraf_system_v1 WITH PASSWORD '<password>'
> GRANT ALL ON "telegraf_system_v1" TO "telegraf_system_v1"
> CREATE USER telegraf_system_v1_reader WITH PASSWORD '<password>'
> GRANT READ ON "telegraf_system_v1" TO "telegraf_system_v1_reader"
>
> CREATE DATABASE telegraf_infra_v1
> USE telegraf_infra_v1
> CREATE USER telegraf_infra_v1 WITH PASSWORD '<password>'
> GRANT ALL ON "telegraf_infra_v1" TO "telegraf_infra_v1"
> CREATE USER telegraf_infra_v1_reader WITH PASSWORD '<password>'
> GRANT READ ON "telegraf_infra_v1" TO "telegraf_infra_v1_reader"
```

참고: [Authentication and authorization in InfluxDB](https://docs.influxdata.com/influxdb/v1.5/query_language/authentication_and_authorization/)

---

# 2. Grafana

## 2-A. Ansible

```bash
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-grafana.yml
```

## 2-B. Manual

```bash
$
```

---

# 3. Telegraf Kafka Consumer

## 3-A. Ansible

```bash
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-telegraf-consumer.yml
```

## 3-B. Manual

```bash
$
```
