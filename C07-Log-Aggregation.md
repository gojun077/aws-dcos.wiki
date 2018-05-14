# A. Ansible

## A-1. Elasticsearch Master+Data+Ingest Nodes

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-es6-data.yml

# install elasticsearch
$ ansible-playbook -i inventories/platform/ -e zone=a install-es6-data.yml
```

## A-2. Elasticsearch Coordinationg Nodes

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-es6-coord.yml

# install elasticsearch
$ ansible-playbook -i inventories/platform/ -e zone=a install-es6-coord.yml
```

## A-3. Kibana

``` bash
# install kibana on elasticsearch coordinating instances
$ ansible-playbook -i inventories/platform/ -e zone=a install-es6-coord-kibana.yml
```

## A-4. Logstash

``` bash
$ ansible-playbook -i inventories/platform/ -e zone=a install-es6-coord-logstash.yml
```

---

# B. Manual

## A-1. Elasticsearch Master+Data+Ingest Nodes
## A-2. Elasticsearch Coordinationg Nodes
## A-3. Kibana
## A-4. Logstash
