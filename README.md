# Ansible Cisco ACI Network Automation

This project automates configuration and management tasks for Cisco ACI environments using Ansible. It leverages the `cisco.aci` collection and other relevant modules to streamline network operations.

## 📦 Requirements

Before running any playbooks, install the required Ansible collections:

### 1. Install Ansible (if not already installed)

```bash
pip install ansible
```

For certain tasks you also need to have jmespath installed. 

```bash
python3.11 -m pip install jmespath
```

### 2. Install required collections

Install the collections mentioned in the requirements file.

```bash
ansible-galaxy collection install -r requirements.yml
```

## Project Structure
```code
aci-automation/ 
├── group_vars/ 
│ └── aci/ # Group-specific variables for the 'aci' group (e.g., vault.yml, main.yml) 
├── roles/ 
│ ├── aci/ # Role for general ACI configuration tasks 
│ └── contract-handling/ # Role for managing ACI contracts and related objects 
├── aci-inventory.ini # Static inventory file listing ACI controllers 
├── aci.yml # Main playbook for executing ACI automation tasks 
├── ansible.cfg # Ansible configuration file (e.g., paths, vault settings) 
├── README.md # Project documentation 
└── requirements.yml # Ansible collections dependencies
```

## 🙋‍♀️ Maintainers
Lisa Krapp 
