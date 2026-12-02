# Research technical manual version history

| Version | Evidence cutoff | What changed | Publication |
| --- | --- | --- | --- |
| Historical SIEM Runbook v1.0 | Through 9 November 2026 | Early AD/KVM setup and recovery notes; earlier host RAM and VM allocation | Private DOCX only (contains local details) |
| PIDS Reproduction Guide v1.0 | 1 December 2026, before the late-night firewall validation | Two-host hardware, routes, VM baseline, Windows master and proposed experiments | Private PDF only (contains live addresses/interfaces) |
| **Public v1.1** | **1 December 2026 late-night validation** | Reconciled historical status, recorded persistent firewall tests, routing startup regression, manual lifecycle-hook test and outstanding validation | [Sanitized technical manual](PIDS_Technical_Reproduction_Guide_v1.1.md) and [recovery runbook](Infrastructure_Recovery_Runbook_v1.1.md) |
| Future v1.2 | Not yet recorded | Automatic libvirt hook test, guest isolation and first recoverable domain-joined endpoint | Planned |
| Future v1.3 | Not yet recorded | Windows telemetry and Sysmon/Wazuh verification | Planned |

A new Git revision is not automatically a new experiment or evidence date. Historical experiments are not to be rewritten to match current infrastructure. AI assistance was used to organize public documents; technical conclusions require operator verification.
