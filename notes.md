
## Add a minimal meta/runtime.yml at the collection level (one per collection) so builds pass cleanly.
```
for coll in analytics compute containers core database docker github helm localhost management networking security storage web; do
  mkdir -p ansible_collections/casa_cloud/$coll/meta
  cat > ansible_collections/casa_cloud/$coll/meta/runtime.yml <<'YAML'
# SPDX-License-Identifier: MIT-0
requires_ansible: '>=2.13'
YAML
done

```


## Create a meta/main.yml in any role that’s missing it.

# allow # comments in interactive zsh (optional)
```
setopt interactivecomments 2>/dev/null || true
for ROLE in ansible_collections/casa_cloud/*/roles/*; do
  if [ -d "$ROLE" ] && [ ! -f "$ROLE/meta/main.yml" ]; then
    mkdir -p "$ROLE/meta"
    cat > "$ROLE/meta/main.yml" <<'YAML'
galaxy_info:
  author: CasaCloud
  description: Role description
  license: MIT
  min_ansible_version: "2.13"
  platforms:
    - name: Ubuntu
      versions: ["all"]
dependencies: []
YAML
    echo "Created $ROLE/meta/main.yml"
  fi
done

# verify
echo "Missing after fix (should be 0):"
find ansible_collections/casa_cloud/*/roles/* -type d \
  -maxdepth 0 ! -exec test -f "{}/meta/main.yml" \; -print
```

## Build one collection to validate the structure (start with core).
```
cd ansible_collections/casa_cloud/core
ansible-galaxy collection build
ls -1 *.tar.gz
cd - >/dev/null

Output:- 
cd ansible_collections/casa_cloud/core
ansible-galaxy collection build
Created collection for casa_cloud.core at Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/core/casa_cloud-core-1.0.0.tar.gz
alokadhao@192 core % ls -1 *.tar.gz
cd - >/dev/null
casa_cloud-core-1.0.0.tar.gz
```

## install the built core collection locally and verify it’s visible.
```
ansible-galaxy collection install ./ansible_collections/casa_cloud/core/casa_cloud-core-1.0.0.tar.gz -p ./collections
ansible-galaxy collection list | grep casa_cloud

Output:- 
 ansible-galaxy collection install ./ansible_collections/casa_cloud/core/casa_cloud-core-1.0.0.tar.gz -p ./collections
ansible-galaxy collection list | grep casa_cloud
Starting galaxy collection install process
[WARNING]: The specified collections path '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections' is not part of the configured Ansible collections paths
'/Users/alokadhao/.ansible/collections:/usr/share/ansible/collections'. The installed collection will not be picked up in an Ansible run, unless within a playbook-adjacent collections directory.
Process install dependency map
Starting collection install process
Installing 'casa_cloud.core:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/core'
casa_cloud.core:1.0.0 was installed successfully
```

## Run a quick syntax check to confirm Ansible can resolve your core collection from the local ./collections path.

```
# make a tiny smoke playbook that only references one core role
cat > playbooks/_smoke_core.yml <<'YAML'
---
- name: Smoke test CasaCloud core
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Include a core role (no execution, just syntax check)
      ansible.builtin.include_role:
        name: casa_cloud.core.create_rg_001
YAML

# ensure Ansible sees the playbook-adjacent collections path
ANSIBLE_COLLECTIONS_PATHS="./collections:${ANSIBLE_COLLECTIONS_PATHS}" \
ansible-playbook -i localhost, -c local playbooks/_smoke_core.yml --syntax-check

```

## Add an ansible.cfg so Ansible always finds your local ./collections (and silence that deprecation warning).
```

cat > ansible.cfg <<'INI'
[defaults]
# Make playbook-adjacent collections the first search path
collections_paths = ./collections:~/.ansible/collections:/usr/share/ansible/collections

# (optional) quiet the deprecation spam locally
deprecation_warnings = False
INI
```

## Build the rest of the collections (excluding core, which is done).
```
for coll in compute containers networking analytics database management storage security web github docker localhost helm; do
  (cd ansible_collections/casa_cloud/$coll && ansible-galaxy collection build)
done

# quick check: list all created tarballs
find ansible_collections/casa_cloud -maxdepth 2 -name '*.tar.gz' -print

Output:-


find ansible_collections/casa_cloud -maxdepth 2 -name '*.tar.gz' -print

Created collection for casa_cloud.compute at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/compute/casa_cloud-compute-1.0.0.tar.gz
Created collection for casa_cloud.containers at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/containers/casa_cloud-containers-1.0.0.tar.gz
Created collection for casa_cloud.networking at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/networking/casa_cloud-networking-1.0.0.tar.gz
Created collection for casa_cloud.analytics at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/analytics/casa_cloud-analytics-1.0.0.tar.gz
Created collection for casa_cloud.database at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/database/casa_cloud-database-1.0.0.tar.gz
Created collection for casa_cloud.management at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/management/casa_cloud-management-1.0.0.tar.gz
Created collection for casa_cloud.storage at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/storage/casa_cloud-storage-1.0.0.tar.gz
Created collection for casa_cloud.security at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/security/casa_cloud-security-1.0.0.tar.gz
Created collection for casa_cloud.web at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/web/casa_cloud-web-1.0.0.tar.gz
Created collection for casa_cloud.github at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/github/casa_cloud-github-1.0.0.tar.gz
Created collection for casa_cloud.docker at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/docker/casa_cloud-docker-1.0.0.tar.gz
Created collection for casa_cloud.localhost at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/localhost/casa_cloud-localhost-1.0.0.tar.gz
Created collection for casa_cloud.helm at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/helm/casa_cloud-helm-1.0.0.tar.gz
ansible_collections/casa_cloud/database/casa_cloud-database-1.0.0.tar.gz
ansible_collections/casa_cloud/docker/casa_cloud-docker-1.0.0.tar.gz
ansible_collections/casa_cloud/core/casa_cloud-core-1.0.0.tar.gz
ansible_collections/casa_cloud/security/casa_cloud-security-1.0.0.tar.gz
ansible_collections/casa_cloud/web/casa_cloud-web-1.0.0.tar.gz
ansible_collections/casa_cloud/networking/casa_cloud-networking-1.0.0.tar.gz
ansible_collections/casa_cloud/management/casa_cloud-management-1.0.0.tar.gz
ansible_collections/casa_cloud/storage/casa_cloud-storage-1.0.0.tar.gz
ansible_collections/casa_cloud/github/casa_cloud-github-1.0.0.tar.gz
ansible_collections/casa_cloud/compute/casa_cloud-compute-1.0.0.tar.gz
ansible_collections/casa_cloud/localhost/casa_cloud-localhost-1.0.0.tar.gz
ansible_collections/casa_cloud/containers/casa_cloud-containers-1.0.0.tar.gz
ansible_collections/casa_cloud/helm/casa_cloud-helm-1.0.0.tar.gz
ansible_collections/casa_cloud/analytics/casa_cloud-analytics-1.0.0.tar.gz

```

## install all CasaCloud collections from their local tarballs
```
for pkg in ansible_collections/casa_cloud/*/*.tar.gz; do
  ansible-galaxy collection install "$pkg" -p ./collections
done

Output:-

for pkg in ansible_collections/casa_cloud/*/*.tar.gz; do
  ansible-galaxy collection install "$pkg" -p ./collections
done
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.analytics:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/analytics'
casa_cloud.analytics:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.compute:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/compute'
casa_cloud.compute:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.containers:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/containers'
casa_cloud.containers:1.0.0 was installed successfully
Starting galaxy collection install process
Nothing to do. All requested collections are already installed. If you want to reinstall them, consider using `--force`.
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.database:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/database'
casa_cloud.database:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.docker:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/docker'
casa_cloud.docker:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.github:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/github'
casa_cloud.github:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.helm:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/helm'
casa_cloud.helm:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.localhost:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/localhost'
casa_cloud.localhost:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.management:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/management'
casa_cloud.management:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.networking:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/networking'
casa_cloud.networking:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.security:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/security'
casa_cloud.security:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.storage:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/storage'
casa_cloud.storage:1.0.0 was installed successfully
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'casa_cloud.web:1.0.0' to '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/collections/ansible_collections/casa_cloud/web'
casa_cloud.web:1.0.0 was installed successfully

```

## Add a minimal README.md to every role (Galaxy requires a role README).
```
for ROLE in ansible_collections/casa_cloud/*/roles/*; do
  if [ -d "$ROLE" ] && [ ! -f "$ROLE/README.md" ]; then
    ROLE_NAME=$(basename "$ROLE")
    COLLECTION_NAME=$(basename "$(dirname "$(dirname "$ROLE")")")
    mkdir -p "$ROLE"
    cat > "$ROLE/README.md" <<EOF
# $ROLE_NAME

Part of **casa_cloud.$COLLECTION_NAME**.

## Summary
Short description of what **$ROLE_NAME** does.

## Requirements
- Ansible >= 2.13

## Role Variables
Document variables here (with defaults from \`defaults/main.yml\` if any).

## Example Playbook
\`\`\`yaml
- hosts: localhost
  gather_facts: false
  roles:
    - casa_cloud.$COLLECTION_NAME.$ROLE_NAME
\`\`\`

## License
MIT
EOF
    echo "Created $ROLE/README.md"
  fi
done


Output:- 

Created ansible_collections/casa_cloud/containers/roles/check_aks_access_to_acr_001/README.md
Created ansible_collections/casa_cloud/containers/roles/create_aks_001/README.md
Created ansible_collections/casa_cloud/containers/roles/get_aks_id_001/README.md
Created ansible_collections/casa_cloud/containers/roles/get_aks_kubelet_identity_clientid_001/README.md
Created ansible_collections/casa_cloud/containers/roles/login_aks_001/README.md
Created ansible_collections/casa_cloud/core/roles/create_rg_001/README.md
Created ansible_collections/casa_cloud/core/roles/create_rg_arm_001/README.md
Created ansible_collections/casa_cloud/core/roles/delete_rg_001/README.md
Created ansible_collections/casa_cloud/core/roles/login_azure_001/README.md
Created ansible_collections/casa_cloud/core/roles/login_azure_sp_cert_01/README.md
Created ansible_collections/casa_cloud/docker/roles/build_image_001/README.md
Created ansible_collections/casa_cloud/docker/roles/check_docker_available_001/README.md
Created ansible_collections/casa_cloud/docker/roles/push_image_001/README.md
Created ansible_collections/casa_cloud/docker/roles/remove_image_from_local_001/README.md
Created ansible_collections/casa_cloud/github/roles/check_git_availabe_001/README.md
Created ansible_collections/casa_cloud/github/roles/git_clone_001/README.md
Created ansible_collections/casa_cloud/helm/roles/check_helm_availabe_001/README.md
Created ansible_collections/casa_cloud/helm/roles/helm_install_001/README.md
Created ansible_collections/casa_cloud/localhost/roles/create_folder_001/README.md
Created ansible_collections/casa_cloud/localhost/roles/remove_folder_001/README.md
Created ansible_collections/casa_cloud/management/roles/create_azure_container_registry_001/README.md
Created ansible_collections/casa_cloud/management/roles/create_grafana_workspace_001/README.md
Created ansible_collections/casa_cloud/management/roles/create_log_workspace_001/README.md
Created ansible_collections/casa_cloud/management/roles/create_monitor_workspace_001/README.md
Created ansible_collections/casa_cloud/management/roles/create_user_001/README.md
Created ansible_collections/casa_cloud/management/roles/delete_user_001/README.md
Created ansible_collections/casa_cloud/management/roles/get_azure_container_registry_id_001/README.md
Created ansible_collections/casa_cloud/management/roles/get_grafana_workspace_id_001/README.md
Created ansible_collections/casa_cloud/management/roles/get_log_workspace_id_001/README.md
Created ansible_collections/casa_cloud/management/roles/get_monitor_workspace_id_001/README.md
Created ansible_collections/casa_cloud/management/roles/get_user_details_001/README.md
Created ansible_collections/casa_cloud/management/roles/login_azure_container_registry_001/README.md
Created ansible_collections/casa_cloud/networking/roles/create_subnets_001/README.md
Created ansible_collections/casa_cloud/networking/roles/create_vnet_001/README.md
Created ansible_collections/casa_cloud/networking/roles/get_subnets_id_001/README.md
Created ansible_collections/casa_cloud/security/roles/assign_rbac_001/README.md
Created ansible_collections/casa_cloud/security/roles/delete_rbac_assignment_001/README.md
Created ansible_collections/casa_cloud/security/roles/get_assigned_rbac_001/README.md

```

## Publish one collection (start with core) to Ansible Galaxy.
(Grab your token from Galaxy → your avatar → API token. Replace <YOUR_GALAXY_TOKEN>.)

```
ansible-galaxy collection publish \
  ansible_collections/casa_cloud/core/casa_cloud-core-1.0.0.tar.gz \
  --api-key <YOUR_GALAXY_TOKEN>
```

## Rebuild the core collection (to include the new role READMEs) and republish.
cd ansible_collections/casa_cloud/core
rm -f casa_cloud-core-*.tar.gz
ansible-galaxy collection build
ansible-galaxy collection publish ./casa_cloud-core-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

## Add readme to the container collection 
```
# create README.md and meta/main.yml for any containers role that lacks them
for ROLE in ansible_collections/casa_cloud/containers/roles/*; do
  [ -d "$ROLE" ] || continue

  # README.md
  if [ ! -f "$ROLE/README.md" ]; then
    ROLE_NAME=$(basename "$ROLE")
    cat > "$ROLE/README.md" <<EOF
# $ROLE_NAME

Part of **casa_cloud.containers**.

## Summary
Short description of what **$ROLE_NAME** does.

## Requirements
- Ansible >= 2.13

## Role Variables
Document variables here (with defaults from \`defaults/main.yml\` if any).

## Example Playbook
\`\`\`yaml
- hosts: localhost
  gather_facts: false
  roles:
    - casa_cloud.containers.$ROLE_NAME
\`\`\`

## License
MIT
EOF
    echo "Created $ROLE/README.md"
  fi

  # meta/main.yml
  if [ ! -f "$ROLE/meta/main.yml" ]; then
    mkdir -p "$ROLE/meta"
    cat > "$ROLE/meta/main.yml" <<'YAML'
galaxy_info:
  author: CasaCloud
  description: Role description
  license: MIT
  min_ansible_version: "2.13"
  platforms:
    - name: Ubuntu
      versions: ["all"]
dependencies: []
YAML
    echo "Created $ROLE/meta/main.yml"
  fi
done

# show any containers roles still missing README or meta
echo "Missing README:"
find ansible_collections/casa_cloud/containers/roles/* -maxdepth 0 -type d ! -exec test -f "{}/README.md" \; -print
echo "Missing meta/main.yml:"
find ansible_collections/casa_cloud/containers/roles/* -maxdepth 0 -type d ! -exec test -f "{}/meta/main.yml" \; -print

```



## Rebuild the containers artifact and confirm each role’s README.md (and meta/main.yml) is inside the tarball.
```
cd ansible_collections/casa_cloud/containers
rm -f casa_cloud-containers-*.tar.gz
ansible-galaxy collection build

# inspect the tarball to ensure READMEs & meta are included
tar -tzf casa_cloud-containers-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq

Output:- 
Created collection for casa_cloud.containers at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/containers/casa_cloud-containers-1.0.0.tar.gz
roles/check_aks_access_to_acr_001/meta/main.yml
roles/check_aks_access_to_acr_001/README.md
roles/create_aks_001/meta/main.yml
roles/create_aks_001/README.md
roles/get_aks_id_001/meta/main.yml
roles/get_aks_id_001/README.md
roles/get_aks_kubelet_identity_clientid_001/meta/main.yml
roles/get_aks_kubelet_identity_clientid_001/README.md
roles/login_aks_001/meta/main.yml
roles/login_aks_001/README.md
```

## Publish the containers collection to Galaxy.
```
cd - >/dev/null
cd ansible_collections/casa_cloud/containers
ansible-galaxy collection build
ansible-galaxy collection publish ./casa_cloud-containers-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

Output:-

ERROR! The file '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/containers/casa_cloud-containers-1.0.0.tar.gz' already exists. You can use --force to re-create the collection artifact.
Publishing collection artifact '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/containers/casa_cloud-containers-1.0.0.tar.gz' to default https://galaxy.ansible.com/api/
Collection has been published to the Galaxy server default https://galaxy.ansible.com/api/
Waiting until Galaxy import task https://galaxy.ansible.com/api/v3/imports/collections/019a1cb3-9c09-71f2-870b-23330913a535/ has completed
Collection has been successfully published and imported to the Galaxy server default https://galaxy.ansible.com/api/
```

## Build and publish the networking collection.
```
# build
cd ansible_collections/casa_cloud/networking
rm -f casa_cloud-networking-*.tar.gz
ansible-galaxy collection build

# (quick sanity: ensure role READMEs & meta exist in the tarball)
tar -tzf casa_cloud-networking-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq

# publish
ansible-galaxy collection publish ./casa_cloud-networking-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null
```

## Build and publish the management collection.
```
cd ansible_collections/casa_cloud/management
rm -f casa_cloud-management-*.tar.gz
ansible-galaxy collection build

# quick sanity: confirm each role has README.md + meta/main.yml inside the tarball
tar -tzf casa_cloud-management-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq

# publish to Galaxy
ansible-galaxy collection publish ./casa_cloud-management-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

Output:- 
cd ansible_collections/casa_cloud/management
rm -f casa_cloud-management-*.tar.gz
ansible-galaxy collection build

# quick sanity: confirm each role has README.md + meta/main.yml inside the tarball
tar -tzf casa_cloud-management-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq

# publish to Galaxy
ansible-galaxy collection publish ./casa_cloud-management-1.0.0.tar.gz --api-key 6c4103467733bc728253adfca6c3fe686b6922c8
cd - >/dev/null
```

## Build and publish the security collection.
```
cd ansible_collections/casa_cloud/security
rm -f casa_cloud-security-*.tar.gz
ansible-galaxy collection build

# sanity check: READMEs + meta included
tar -tzf casa_cloud-security-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq

# publish
ansible-galaxy collection publish ./casa_cloud-security-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

Output:-

Created collection for casa_cloud.security at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/security/casa_cloud-security-1.0.0.tar.gz
roles/assign_rbac_001/meta/main.yml
roles/assign_rbac_001/README.md
roles/delete_rbac_assignment_001/meta/main.yml
roles/delete_rbac_assignment_001/README.md
roles/get_assigned_rbac_001/meta/main.yml
roles/get_assigned_rbac_001/README.md
Publishing collection artifact '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/security/casa_cloud-security-1.0.0.tar.gz' to default https://galaxy.ansible.com/api/
Collection has been published to the Galaxy server default https://galaxy.ansible.com/api/
Waiting until Galaxy import task https://galaxy.ansible.com/api/v3/imports/collections/019a1cb9-0b7d-7a16-8e4e-a9e90c605336/ has completed
Collection has been successfully published and imported to the Galaxy server default https://galaxy.ansible.com/api/
```

## Build and publish the analytics collection.

```
cd ansible_collections/casa_cloud/analytics
rm -f casa_cloud-analytics-*.tar.gz
ansible-galaxy collection build
```
# quick sanity: confirm role READMEs + meta exist in the tarball
tar -tzf casa_cloud-analytics-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq || true

publish to Galaxy
```
ansible-galaxy collection publish ./casa_cloud-analytics-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

Output:- 

rm -f casa_cloud-analytics-*.tar.gz
ansible-galaxy collection build

# quick sanity: confirm role READMEs + meta exist in the tarball
tar -tzf casa_cloud-analytics-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq || true

 publish to Galaxy

ansible-galaxy collection publish ./casa_cloud-analytics-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null
Created collection for casa_cloud.analytics at /Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/analytics/casa_cloud-analytics-1.0.0.tar.gz
Publishing collection artifact '/Users/alokadhao/Documents/github/imagincloud/casacloud-ansible-collections/ansible_collections/casa_cloud/analytics/casa_cloud-analytics-1.0.0.tar.gz' to default https://galaxy.ansible.com/api/
Collection has been published to the Galaxy server default https://galaxy.ansible.com/api/
Waiting until Galaxy import task https://galaxy.ansible.com/api/v3/imports/collections/019a1cba-8e36-7acf-928e-3c842791ef67/ has completed
Collection has been successfully published and imported to the Galaxy server default https://galaxy.ansible.com/api/
```

# Build and publish the database collection.
```
cd ansible_collections/casa_cloud/database
rm -f casa_cloud-database-*.tar.gz
ansible-galaxy collection build

# sanity check: role READMEs + meta present (ok if no output if you have no roles yet)
tar -tzf casa_cloud-database-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq || true

# publish
ansible-galaxy collection publish ./casa_cloud-database-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

```

## Build and publish the compute collection
```
cd ansible_collections/casa_cloud/compute
rm -f casa_cloud-compute-*.tar.gz
ansible-galaxy collection build

# (optional) sanity check: confirm role READMEs + meta files are packed
tar -tzf casa_cloud-compute-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq || true

# publish to Galaxy
ansible-galaxy collection publish ./casa_cloud-compute-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null

```

## Build and publish the storage collection.
```
cd ansible_collections/casa_cloud/storage
rm -f casa_cloud-storage-*.tar.gz
ansible-galaxy collection build

# sanity check (optional)
tar -tzf casa_cloud-storage-1.0.0.tar.gz | grep -E 'roles/.*/(README\.md|meta/main\.yml)' | sort | uniq || true

# publish
ansible-galaxy collection publish ./casa_cloud-storage-1.0.0.tar.gz --api-key <YOUR_GALAXY_TOKEN>
cd - >/dev/null
```

## Build and publish all the collections at once 

```
API_KEY="6c4103467733bc728253adfca6c3fe686b6922c8"

# 1) Build (force re-create tarballs so they include any recent fixes)
for coll in analytics compute containers core database docker github helm localhost management networking security storage web; do
  (
    cd "ansible_collections/casa_cloud/$coll" || exit 0
    ansible-galaxy collection build --force
  )
done

# 2) Publish them all; continue even if a version already exists
for pkg in ansible_collections/casa_cloud/*/*.tar.gz; do
  echo "Publishing $pkg ..."
  ansible-galaxy collection publish "$pkg" --api-key "$API_KEY" || echo "Note: $pkg may already be published or failed — continuing"
done
```

## Verify install from Galaxy (not local tarballs) and run a quick smoke check.
```
# fresh install from Galaxy server
ansible-galaxy collection install casa_cloud.core:1.0.0 --force

# syntax-check a tiny playbook that uses a published role
cat > playbooks/_smoke_from_galaxy.yml <<'YAML'
---
- name: Smoke test CasaCloud core from Galaxy
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Include core role
      ansible.builtin.include_role:
        name: casa_cloud.core.create_rg_001
YAML

ansible-playbook -i localhost, -c local playbooks/_smoke_from_galaxy.yml --syntax-check

```

## Create a single requirements file so anyone can install all your collections from Galaxy in one go.

```
mkdir -p collections
cat > collections/requirements.yml <<'YAML'
collections:
  - name: casa_cloud.core
    version: "==1.0.0"
  - name: casa_cloud.containers
    version: "==1.0.0"
  - name: casa_cloud.networking
    version: "==1.0.0"
  - name: casa_cloud.management
    version: "==1.0.0"
  - name: casa_cloud.security
    version: "==1.0.0"
  - name: casa_cloud.analytics
    version: "==1.0.0"
  - name: casa_cloud.database
    version: "==1.0.0"
  - name: casa_cloud.compute
    version: "==1.0.0"
  - name: casa_cloud.storage
    version: "==1.0.0"
  - name: casa_cloud.web
    version: "==1.0.0"
  - name: casa_cloud.github
    version: "==1.0.0"
  - name: casa_cloud.docker
    version: "==1.0.0"
  - name: casa_cloud.localhost
    version: "==1.0.0"
  - name: casa_cloud.helm
    version: "==1.0.0"
YAML

# test it:
ansible-galaxy collection install -r collections/requirements.yml --force
```