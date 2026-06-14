Automated Cisco Switched Network with Ansible (CML)
> Automated Cisco switched network built on Cisco Modeling Labs (CML) and configured entirely with Ansible — VLANs, 802.1Q trunks, inter-VLAN routing, HSRP redundancy and security hardening. Infrastructure-as-Code with roles and Ansible Vault.
Tech stack: Cisco Modeling Labs (CML-Free) · Cisco IOS (IOLv / IOLvL2) · Ubuntu 24.04 · Ansible (`cisco.ios`, Paramiko) · Ansible Vault · Git
Highlights
5-node lab on CML: 2 distribution routers (R1/R2), 2 access switches (ALS1/ALS2), 1 Ansible controller.
TP1 — Switching: VLANs, 802.1Q trunks, native VLAN — Ansible role `baseline_l2` (idempotent via `ios_vlans`).
TP2 — Redundancy: inter-VLAN routing (router-on-a-stick) and HSRP with load balancing — role `hsrp`.
TP3 — Hardening: SSH hardening, login banner, password encryption, VTY timeouts — role `hardening`.
Internet edge: NAT/PAT on R1 via a CML External Connector (groundwork for a future services lab).
Security & IaC best practices: secrets encrypted with Ansible Vault, project versioned with Git, `--check` simulation before apply.
Validated high availability: HSRP failover tested (active/standby) with a protected management VLAN.
Repository structure
```
lab-ansible/
├── ansible.cfg
├── inventory.ini
├── group_vars/network/   (main.yml + vault.yml [encrypted])
├── host_vars/            (ALS1, ALS2, R1, R2)
├── roles/                (baseline_l2, hardening, hsrp)
├── site.yml              (master playbook)
├── backup.yml / save.yml
└── README.md
```
How to run
```bash
cd lab-ansible
ansible-playbook backup.yml --ask-vault-pass            # backup first (safety net)
ansible-playbook site.yml   --ask-vault-pass --check    # simulate
ansible-playbook site.yml   --ask-vault-pass            # apply
ansible-playbook save.yml   --ask-vault-pass            # write memory

