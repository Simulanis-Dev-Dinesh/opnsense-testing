# opnsense-testing

CyberCZ sandbox definition for **OPNsense-Firewall** (apache/mysql-testing pattern).

- Glance image: `OPNsense-Firewall`
- mgmt_user: `root`
- flavor: `mcte.webdashboard`
- group: `freebsd`

Wazuh manager IP and MCTE tags come from `provisioning/playbook.yml`.
The agent reads `/var/log/filter/wazuh.log`. OPNsense writes RFC5424 lines to `/var/log/filter/latest.log`, and the playbook rewrites those into BSD syslog so the Wazuh pf decoder can read them.
Put image-specific behavior in `provisioning/roles/custom-configuration/tasks/custom.yml`.
