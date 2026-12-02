# Home lab SIEM / PIDS — infrastructure configuration and recovery runbook

**Version 1.1 — 1 December 2026**  
**Role:** Rebuild orientation and recovery checklist for the **independent** research laboratory.  
**Historical source:** *Home Lab SIEM Technical Runbook v1.0* (prepared 1 December from conversation through 9 November) plus subsequent December configuration evidence. This public guide omits private machine addresses and sensitive operational files.

> **Warning:** Verification commands are not instructions to rebuild a working system. A domain controller must not be destroyed or rebuilt to check service health. Back up AD system state, UEFI data, vTPM and virtual disks before any recovery.

## A. Identify the environment and recovery scope

The *earlier* environment used an under-provisioned Ubuntu KVM mini-PC, a Windows Server 2025 desktop-experience domain controller, and separate Linux Audit/Falco research work. By December, the identity host had been upgraded to approximately 24 GB installed RAM and the Windows Server VM to four vCPUs and approximately 13 GiB allocated RAM. The additional HP/KVM endpoint host carries the Windows master.

Do **not** use old v1.0 VM resource sizes as authoritative live settings. The Wazuh installation recorded in the October experiment notebook and the December Windows identity infrastructure are separate snapshots and must be reconciled during any restore.

## B. Read-only host inventory

```bash
hostnamectl
lscpu
free -h
df -h /
sudo virsh -c qemu:///system list --all
sudo virsh -c qemu:///system net-list --all
sudo virsh -c qemu:///system pool-list --all
ip -br address
ip route
```

Record results privately and confirm device identity before touching network XML, storage pools or systemd units.

## C. Domain controller recovery prerequisites

The original Windows Server setup accidentally installed **Server Core**; Desktop Experience required a new installation. The present server already runs Desktop Experience and the `research.test` forest; **do not rerun installation or promotion commands**.

Before planned recovery:
- Verify the VM is running and reachable over its isolated bridge.
- Inspect Windows Server AD DS, DNS, KDC, Netlogon and NTDS service state.
- Check domain name, authoritative DNS A/SRV records, SYSVOL/NETLOGON availability, `dcdiag`, NTP and event logs.
- Keep an AD-aware **system-state backup** in addition to a hypervisor-level crash-consistent/cold backup.
- Retain the domain recovery credentials offline in an approved password manager; do not store them in GitHub.

**Selected guest-side checks:**

```powershell
Get-ADDomain
Get-ADForest
Get-Service DNS,KDC,Netlogon,NTDS
Get-NetIPConfiguration
Get-DnsServerZone
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.research.test
dcdiag /test:Services /test:Advertising /test:DNS
Get-SmbShare -Name SYSVOL,NETLOGON
w32tm /query /status
```

Recorded service availability is not a claim that every command above passed. Investigate errors before domain-joining more clients.

## D. Network recovery order

1. Check physical LAN connectivity, host-local clock and expected NetworkManager profile.
2. Confirm isolated libvirt networks exist and are active; confirm their NAT/routed semantics and bridges.
3. Confirm static routes between host subnets.
4. Confirm `net.ipv4.ip_forward = 1` where forwarding is required.
5. Confirm nftables custom tables **and** all libvirt-managed tables coexist.
6. Confirm the narrowly scoped AD exceptions precede libvirt FORWARD jumps, and the NAT exemption precedes libvirt NAT jumps.
7. Confirm local domain-controller ping/DNS succeeds **after guest startup**.
8. Confirm cross-host host-side DNS/SRV and selected TCP ports.
9. Finally, test a disposable guest's **permitted and forbidden** connections before reconnecting the Windows master.

The 1 December session diagnosed a **real startup race**: libvirt service startup completed before virtual networks inserted their forwarding rules. A revised idempotent priority-correction helper and libvirt network lifecycle hook were installed. *Manual* hook invocation succeeded; automatic lifecycle execution remains **pending**. Read [deployment evidence](../02-docs/04-dec-2026-identity-lab.md), not an outdated v1.0 temporary iptables recipe, before recovering routing.

## E. Safe host configuration backups

The operator's local baseline uses a root-only configuration archive and `SHA256SUMS` to compare files. Public examples should never expose true IP assignments, private MAC addresses, credentials, WireGuard/private keys or unredacted firewall exports. Store full backups in encrypted, access-controlled offline/off-host storage.

A backup set should include:
- Virtual network XML and inactive VM XML.
- Relevant nftables scripts and service units, libvirt hooks and custom routing scripts.
- NetworkManager profiles and sysctl overrides (private: may expose network details or secrets).
- Chrony configuration and package/OS versions.
- Hash manifest, date, host role and commit SHA.
- VM disk files, NVRAM and vTPM state *when VM is safely shut down and the capture is coherent*; restore-test in an isolated recovery network.
- Active Directory system-state backup using a supported Windows Server backup method.

See [backup policy](backup-and-recovery-policy.md) for scheduling and retention.

## F. Windows master preservation

Do not run `Sysprep` until endpoint isolation, OS/licensing checks, Defender/Firewall state, clock/DNS and recovery backup are verified. Keep the master powered off and its NIC disconnected until the updated firewall policy passes. Avoid reusing the master OS machine identity or vTPM across clones. Keep one sealed, documented master and deploy test clones.

## G. Linux provenance experiment recovery

The historical guide records preliminary process-chain evidence and separate Audit/Falco corroboration. Verify the current agent and collector state before interpreting an old dashboard screenshot as present functionality. Published experiment scripts and graph artifacts are under [01-experiments](../01-experiments/). Raw logs remain private; correlate host identity, process lifetime, timestamps and event serials to avoid mistaking PID reuse or temporal proximity for causation.

## H. Restore-validation acceptance criteria

A recovery is not complete merely because the hypervisor reports VMs as `running`. Minimum checks:
- System boots, configuration signatures match and custom firewall rules remain in expected order.
- AD domain controller starts, advertises required services and answers authoritative DNS.
- Cross-host host-side traffic follows the documented allowlist.
- Guest traffic is positively and negatively tested for segmentation and DNS-mediated egress.
- Windows client can authenticate to the *test* domain with a synthetic account when guest deployment is ready.
- Endpoint telemetry appears with source/time identifiers and can be tied to controlled ground truth.
- Any discrepancy is recorded before further experiments.

## I. Historical changes and known non-equivalences

| Earlier v1.0 runbook | December v1.1 treatment |
| --- | --- |
| Mini-PC with approximately 8 GB installed RAM; 2-vCPU/4-GiB server VM | Historical only; current hardware and VM resources are higher |
| Instructions to create the forest and lab network | Reproduction for a **new disposable environment only**, not for the live forest |
| Wazuh location/transport still under investigation | Preserve October Wazuh baseline as dated evidence; re-check current deployment |
| Synthetic OU and accounts originally shown as future tasks | Later verified as 65 disabled synthetic accounts |
| Firewall persistence not yet documented | Both host firewall tables survived reboot; hook automation still pending |
| Windows master not included | Present on separate host, but still powered off and disconnected |
| Linux graph feasibility reported | Retained as limited prior experiment, not a detector benchmark |

**Limitations:** This is a sanitized recovery *orientation*, not a turnkey restore image or guaranteed recovery time. The private original runbook must be retained with system-specific backups and validated restore procedures.
