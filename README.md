<h1 align="center">🚀 CasaCloud Ansible Collections</h1>

<p align="center">
  <b>A unified suite of Ansible automation collections for Azure, AKS, ACR, and Cloud Infrastructure</b><br/>
  <i>Built and maintained by <a href="https://github.com/Casa-Cloud">CasaCloud</a></i>
</p>

<p align="center">
  <a href="https://galaxy.ansible.com/casa_cloud">
    <img src="https://img.shields.io/badge/Ansible_Galaxy-casa__cloud-blue?logo=ansible&logoColor=white" alt="Ansible Galaxy">
  </a>
  <a href="https://galaxy.ansible.com/casa_cloud/core">
    <img src="https://img.shields.io/badge/Core-Collection-success?logo=azure-pipelines&logoColor=white" alt="Core Collection">
  </a>
  <a href="https://github.com/Casa-Cloud/casacloud-ansible-collections/stargazers">
    <img src="https://img.shields.io/github/stars/Casa-Cloud/casacloud-ansible-collections?color=yellow&style=flat-square" alt="GitHub Stars">
  </a>
  <a href="https://github.com/Casa-Cloud/casacloud-ansible-collections/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/Casa-Cloud/casacloud-ansible-collections/ansible-lint.yml?label=CI%20Lint&logo=githubactions&logoColor=white" alt="CI Lint Status">
  </a>
</p>

---

## 🧩 Overview

**CasaCloud Ansible Collections** provide modular and reusable automation for Azure-based environments, including:

- 🏗️ **Core** – Azure auth, resource groups, service principals  
- ☸️ **Containers** – AKS clusters and ACR management  
- 🌐 **Networking** – VNets, subnets, and connectivity  
- 🔐 **Security** – RBAC roles, assignments, and identity setup  
- 📊 **Management** – Log Analytics, Grafana, and monitoring  
- ⚙️ **Compute**, **Database**, **Storage**, **Web**, **Helm**, and more  

All published under your namespace 👉 [**casa_cloud on Ansible Galaxy**](https://galaxy.ansible.com/casa_cloud).

---

## 🪄 Quick Install

Install **all collections** from Galaxy in one go:
```bash
ansible-galaxy collection install -r collections/requirements.yml

```
