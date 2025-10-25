# CasaCloud Ansible Usage Guide

## Installing Collections
```bash
ansible-galaxy collection install -r collections/requirements.yml
```
## Listing Installed Collections

```
ansible-galaxy collection list | grep casa_cloud
```

## Updating Collections
ansible-galaxy collection install -r collections/requirements.yml --force


## 

# create the collections under ansible_collections/
```
for coll in core compute containers networking analytics database management storage security web github docker localhost helm; do
  ansible-galaxy collection init casa_cloud.$coll --init-path ./ansible_collections
done
```