# A. Ansible

```bash
# create aws ec2 instances
$ ansible-playbook -i inventories/platform/ -e zone=a ec2-dcos-master.yml

# install DC/OS master
$ ansible-playbook -i inventories/platform/ -e zone=a install-dcos-master.yml
```

---

# B. Manual
