# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-dcos-mlb-external.yml

# install marathon-lb grouped external on DC/OS agent
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-mlb-external.yml
```

---

# B. Manual
