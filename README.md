# opnsense-testing

CyberCZ sandbox definition for **OPNsense-Firewall** (apache/mysql-testing pattern).

- Glance image: `OPNsense-Firewall`
- mgmt_user: `root`
- flavor: `mcte.webdashboard`
- group: `freebsd`

Wazuh manager IP and MCTE tags come from `provisioning/playbook.yml`.
Put image-specific behavior in `provisioning/roles/custom-configuration/tasks/custom.yml`.
