# PIDS research laboratory — technical configuration and reproduction guide

**Version:** 1.1 · **Baseline:** 1 December 2026 · **Project:** Independent SME SOC / provenance-assisted incident reconstruction  
**Status:** Living research manual. This is **not** a single executable build script.  
**Source history:** Based on the privately retained *PIDS Technical Reproduction Guide v1.0* (12 pages / 38 sections) and the independently documented 1 December firewall validation. The previous document is not published because it contains live topology details.

## 1. Objective and experimental boundary

Model a resource-constrained SME using a Windows Server identity service, synthetic users, Windows/Linux endpoints and selected Wazuh, Sysmon, Falco and Linux Audit telemetry. The *future* comparison asks whether evidence-supported causal reconstruction adds investigative value over event/alert correlation with matched input and controlled telemetry loss. Infrastructure reachability is **not** a PIDS accuracy or attack-detection measurement.

**Lab restrictions:** No employer or customer data. No actual employee accounts. No credential material, private LAN addresses, machine identifiers or raw logs in the public repository. Conduct potentially disruptive tests only after demonstrating guest isolation.

## 2. Physical hosts (December identity-testbed extension)

| Lab role | Observed hardware/platform | Status at 1 Dec |
| --- | --- | --- |
| Host A — identity | Ubuntu/KVM, Ryzen 7 4700U class, approximately 24 GB installed RAM | Operating; AD VM autostarts |
| Host B — Windows endpoints / future analysis | Ubuntu/KVM, Xeon E5-2650 v4, 32 GB RAM, RTX 3060 12 GB | Operating; Windows master powered off |
| Windows Server guest | Server 2025 Standard Desktop Experience; four vCPU, approximately 13 GiB RAM | AD DS and DNS running |
| Windows 11 master guest | Windows 11 Professional, four vCPU, 8 GiB RAM, UEFI Secure Boot, TPM 2.0 | Workgroup master; off; network link down |

The RTX GPU driver was observed working, but PyTorch/CUDA model execution and published PIDS benchmarking were **not verified**. The earlier October SIEM configuration in [01-network-architecture](../02-docs/01-network-architecture.md) is a distinct, dated snapshot. Do not assume every service from that earlier installation is currently running on these two hosts.

## 3. Architecture and segmentation

Two libvirt networks host identity and endpoint VMs on separate physical machines. Host A's identity network is NAT-backed; host B's endpoint network is routed and uses its own virtual bridge. The hosts exchange traffic through explicit persistent static routes. Virtual routing and firewall rules do **not** constitute physical VLANs or full isolation.

For an anonymized diagram and precise test status, see [December identity-lab deployment](../02-docs/04-dec-2026-identity-lab.md).

**Reproduction checks (run separately on each appropriate Ubuntu host; substitute local identifiers):**

```bash
hostnamectl
cat /etc/os-release
lscpu
free -h
df -h /
sudo virsh list --all
sudo virsh net-list --all
ip -br address
ip route
sysctl net.ipv4.ip_forward
```

Do not redefine an existing virtual network simply to verify it. For a new environment, record the libvirt network XML, NAT/routed mode, bridge attachment, DHCP scope, source addresses and DNS forwarding before enabling connectivity.

## 4. Hypervisor, storage and virtual hardware

KVM/QEMU and libvirt are used with virt-manager; Windows 11 requires appropriate UEFI, virtual TPM and storage drivers. Record VM XML and disk formats. QCOW2 is thin-provisioned; ensure free host storage before clone operations.

For inspection only:

```bash
sudo virsh dominfo <VM_NAME>
sudo virsh domblklist <VM_NAME> --details
sudo virsh domiflist <VM_NAME>
sudo virsh dumpxml <VM_NAME> --inactive
sudo virsh pool-list --all
sudo qemu-img info <OFFLINE_QCOW2_PATH>
```

**Do not modify or copy a live VM disk as though it were a consistent backup.** Include UEFI variable storage and vTPM state for Windows guests; Active Directory needs an AD-aware recovery plan.

## 5. Time synchronization and evidence timestamps

Chrony synchronization was observed on both physical hosts; host-to-host precision and Windows guest sync have not been formally benchmarked. Use `chronyc tracking`, `chronyc sources -v`, `timedatectl` and Windows `w32tm /query /status`. Preserve timezone and clock-offset metadata with trial results. Good time synchronization helps event correlation but does not itself establish a causal edge.

## 6. Identity lab and synthetic SME

- Forest and DNS name: `research.test` (synthetic/non-public test domain).
- AD DS, DNS, KDC, Netlogon and NTDS have been observed running.
- Six departments: Management (5), IT (5), Finance (8), HR (7), Engineering (15), Production (25).
- Total: **65 disabled synthetic users**, with departmental global security groups.
- Current domain controller is a standalone lab DC, not a production identity system.

**Read-only verification inside the Windows Server guest (PowerShell as administrator):**

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode
Get-ADForest | Select-Object Name, ForestMode
Get-Service DNS, KDC, Netlogon, NTDS
Get-ADUser -Filter * -SearchBase 'OU=SME-Lab,DC=research,DC=test' |
    Measure-Object
Get-DnsServerZone
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.research.test
dcdiag /test:DNS /test:Advertising
```

Some of these are **recommended checks**, not complete, passed end-to-end health results. Do not recreate the OU tree or accounts on the working domain controller without checking existing objects and a recovery point. A full AD system-state backup remains necessary.

## 7. Windows audit and Windows master baseline

The historical guide records selected Advanced Audit Policy categories enabled on the DC, including authentication, account management and directory service access. It lists candidate security events (for example 4624/4625 logons, 4688 process creation, 4720 account creation, 4740 lockout and 5136 directory modification). **Listing an event ID does not prove collection or that its audit subcategory is enabled.**

The Windows master is not domain-joined and was kept powered off with network link down after host-firewall maintenance. Observed baseline includes Windows 11 Professional, a QEMU guest agent, a VirtIO network adapter, TPM-ready status and UEFI Secure Boot. Guest agent functionality was observed earlier by a successful ping through the added QEMU channel. The master is not yet a generalized template.

Before cloning, verify the current Windows edition/build and licence, Windows Firewall and Defender, time, DNS, disk encryption state, `Sysprep` setup state and that the intended master is actually powered off. Reconfirm VirtIO guest drivers and the QEMU agent. Never duplicate a guest's disk, OVMF variable store or virtual TPM state without deliberate per-clone handling.

**Selected Windows inspection commands:**

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
Get-NetIPConfiguration
Get-TimeZone
w32tm /query /status
Get-MpComputerStatus | Select-Object AMServiceEnabled,AntivirusEnabled,RealTimeProtectionEnabled
Get-NetFirewallProfile | Select-Object Name,Enabled
Get-Tpm
Confirm-SecureBootUEFI
Get-Service *qemu*
```

The earlier guide recorded Audit Mode / OOBE startup difficulties whose precise cause was not established. Do not represent troubleshooting workarounds as a validated image-preparation process. **Sysprep, recoverable master backup and first clone are pending.**

## 8. Cross-host routing and firewall policy

Original live implementations use private host-specific interfaces, paths and addresses; they are **not** reproduced verbatim here.

- Persist host-to-host routes through the correct NetworkManager profiles.
- Each isolated bridge is constrained by an `inet` nftables table with input and forwarding rules at priority -10.
- Permit bridge DHCP/DNS where needed, established replies, and only explicitly approved domain-controller destinations.
- Drop other guest-to-host traffic and disallowed routed egress; restrict IPv6 forwarding through the isolated bridges.
- On the identity host, preserve narrowly scoped iptables FORWARD exceptions and POSTROUTING NAT exemption *ahead of* relevant libvirt jump chains.
- Never flush the entire nftables ruleset when libvirt owns other tables.
- Use exact-match idempotent routing-rule reapplication rather than checking only for rule existence.

**Dec 1 failure and remediation:** After reboot, libvirt initialized network chains after the custom routing systemd service, placing libvirt jumps ahead of lab exceptions. The domain controller was reachable locally after guest startup, but not from the second physical host. A position-correcting routing helper restored access; a libvirt network hook was installed and *manually tested*. The hook's **automatic** behavior after a real network restart/reboot is **not yet verified**. See [incident and evidence log](../development-log/2026-12-01-infrastructure.md).

**Read-only validation:**

```bash
sudo nft list tables
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -t nat -L POSTROUTING -n -v --line-numbers
sudo virsh net-list --all
ip route
sudo systemctl is-active pids-firewall.service
```

The final host-side cross-host tests were positive for ICMP, DNS, LDAP SRV and TCP 53, 88, 135, 389, 445, 464 and 3268. They **do not** demonstrate guest authentication, full AD functionality or absence of unintended egress. Treat WIFI delay observations as exploratory, not a calibrated benchmark.

## 9. Windows client connectivity / domain integration

The earlier guide records that the master VM previously reached the domain controller and resolved identity DNS while temporarily connected. After firewall changes the master was **shut down and disconnected**; those earlier guest-side successes cannot substitute for the required post-change isolation checks.

Plan: verify network policies from a disposable guest; create a **recoverable master backup**; complete `Sysprep /generalize /oobe /shutdown` only once the baseline is accepted; then clone with distinct disk, identity, MAC, UUID, virtual TPM and NVRAM as appropriate. Domain-join the **clone**, not the master. Initial client deployment, OU placement and GPO validation remain pending.

## 10. Security telemetry and provenance work

Previous [Linux experiment records](../01-experiments/) cover controlled authentication, Falco runtime observation, Linux Audit process/file evidence and selected graph construction. The existing Wazuh baseline is a **dated prior observation**. The currently active Windows Wazuh manager/agent path should be discovered and verified rather than assumed.

When the first Windows clone is stable: deploy a version-pinned Sysmon configuration, document security audit policy, enroll Wazuh with unique agent identity, and verify *specific indexed event records*. Distinguish a raw event, a SIEM alert, a correlated timeline and an instrumentation-supported causal dependency. A matched-input A/B/C comparison and loss-controlled reconstruction are future experiments, not present results.

## 11. Research reproducibility per trial

Record: experiment ID, date/time/timezone, operator, VM/host role, OS and sensor versions, network topology version, configuration commit SHA, individual configuration hashes, threat scenario description, ground-truth steps, telemetry source and coverage, known missing events, graph construction logic, output hashes, resource metrics, analyst timing, negative results and deviations.

Prefer dated Markdown protocol/results files and structured CSV/JSON within each experiment folder. Redact local addresses and raw identity information before publishing. Preserve originals privately with integrity hashes.

## 12. Recovery and operating precautions

1. Verify which physical host and libvirt system connection is active.
2. Check the AD domain controller's health before shutting down or changing resources.
3. Back up and validate live configuration and, when appropriate, VM disk/XML/OVMF/vTPM and Active Directory system state.
4. Never use generalized rebuild, `virsh undefine`, disk removal or mass firewall commands as a diagnostic step.
5. Do not reintroduce broad libvirt NAT egress as a workaround for failed isolation.
6. Recheck networking, rules and service state after host reboot **before** reconnecting the master.
7. Maintain separate encrypted off-host backups and periodically test restore.

For a concrete backup policy, see [Backup and recovery protocol](../documentation/backup-and-recovery-policy.md).

## 13. Current accepted state and outstanding tests

| Milestone | Evidence level |
| --- | --- |
| Active Directory forest, DNS, synthetic users and groups | Observed in earlier lab sessions |
| KVM/UEFI/TPM/VirtIO Windows master | Observed; current master off/disconnected |
| Custom nftables tables and local configuration hash checks | Passed across physical host reboots |
| Host-side cross-host AD DNS/TCP reachability after rule correction | Passed |
| Manual libvirt lifecycle hook | Passed |
| Automatic hook post-reboot execution | **Pending** |
| Windows guest isolation post-firewall changes | **Pending** |
| Full guest domain join and Windows SIEM ingestion | **Pending** |
| Master recovery backup and clones | **Pending** |
| Published PIDS benchmark / causal accuracy results | **Pending** |

### Source and disclosure note

The historical v1.0 PDF and early Home Lab SIEM runbook are retained privately. This v1.1 is a sanitized **interpretive update**, not a verbatim copy or a claim that all commands were rerun on 1 December. AI assistance supported editorial organization; the operator remains responsible for technical verification and research conclusions.
