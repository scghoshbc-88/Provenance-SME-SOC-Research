# Independent SME identity-lab extension — 1 December 2026

**Status:** Implemented infrastructure baseline; guest isolation and automated lifecycle regression tests pending.  
**Environment:** Independent home laboratory, not an employer deployment.  
**Evidence:** Operator command outputs from the 1 December 2026 configuration and reboot-validation session. No raw machine exports have been published.

## Purpose

Extend the initial Linux SIEM and provenance experiments with a *separate* identity and Windows endpoint testbed. The extension supports future investigation of authentication, process execution, account changes, and cross-host dependencies under controlled telemetry loss. It is not evidence that the proposed A/B/C provenance comparison has been performed.

The earlier October Wazuh baseline in [01-network-architecture.md](01-network-architecture.md) is a dated snapshot, not an inventory of the new December identity testbed. Existing experiment results are retained unchanged.

## Identity testbed

- Ubuntu/KVM physical host A: Windows Server 2025 domain controller VM, AD DS and DNS.
- An isolated libvirt NAT-backed identity network.
- Test forest/domain: `research.test`, with six organizational departments.
- 65 **synthetic, disabled** user accounts distributed among Management, IT, Finance, HR, Engineering and Production; associated global security groups.
- Ubuntu/KVM physical host B: a Windows 11 master VM intended as a generalized template for subsequent domain-joined clients; currently shut down and with its virtual NIC disconnected.
- A separate libvirt NAT-backed endpoint network on host B.
- Static host-to-host routes and limited forwarding exceptions for identity services and diagnostic connectivity.

**Publication convention:** Private LAN IPs, VM UUIDs, MAC addresses, actual interface names and physical hostnames are intentionally omitted. These values are environment-specific and should be supplied via local variables, not copied from this public note.

```mermaid
flowchart LR
  subgraph LAN["Independent private lab LAN"]
    A["Host A: Ubuntu / KVM"]
    B["Host B: Ubuntu / KVM"]
  end
  subgraph ID["Host A: isolated identity subnet"]
    DC["Windows Server 2025<br/>AD DS + DNS<br/>research.test"]
  end
  subgraph END["Host B: isolated endpoint subnet"]
    W["Windows 11 master<br/>shut down; NIC disconnected"]
  end
  A -->|"libvirt NAT / virtual bridge"| DC
  B -->|"libvirt NAT / virtual bridge"| W
  B -->|"specific host-initiated AD diagnostics, routed via A"| A
  END -.->|"restricted future endpoint-to-DC access"| ID
```

Dashed links are *intended or configured* paths that have not yet been tested from a running Windows guest.

## Firewall and routing architecture

Each host runs an independent `inet` nftables table at **forward priority -10**, ahead of ordinary filter hooks, so that guest-originated traffic is subject to an explicit security policy regardless of later libvirt forwarding rules. The host input policy permits required virtual-network DHCP/DNS/gateway diagnostics and established replies, but drops other guest-to-host traffic on the isolated bridge. IPv6 forwarding involving the isolated bridge is dropped. Exact host address and port allowlists are intentionally kept in private operational configuration.

Host A also uses narrowly scoped iptables FORWARD exceptions for traffic to the domain controller and a POSTROUTING NAT exemption for return traffic toward the endpoint subnet. These rules must be checked relative to libvirt's own jump chains.

The configurations are **defense-in-depth within a home lab**, not a proof of complete isolation. In particular, the same physical LAN remains shared, DNS recursion and source spoofing require separate assessment, and the guest-to-guest case remains untested.

## 1 December 2026 reproducibility incident

**Observed failure:** After host A rebooted, libvirt's FORWARD jump rules preceded the project's forwarding exceptions; the libvirt NAT jump likewise preceded the intended exemption. Host A could reach its local domain controller after the guest finished booting, but host B received network errors and could not reach DNS, Kerberos or LDAP on the domain controller.

**Root cause:** The original routing helper checked *rule existence*, not *rule position*. Its systemd unit ran after `libvirtd.service` was reported started, but before libvirt completed virtual-network initialization. Network-initialization events then inserted jump rules ahead of the project's exceptions.

**Remediation applied:**
1. Updated the helper to delete any existing copy of each exact project rule and reinsert one copy at chain position 1, making repeated execution position-correcting rather than merely presence-checking.
2. Added an executable `/etc/libvirt/hooks/network` lifecycle hook invoking the helper on the `started/begin` network event.
3. Retained the separate systemd routing service and nftables service boot dependencies.
4. Preserved pre-change configuration copies and SHA-256 manifests locally on the hosts.

**Validation observed:**

| Check | Evidence | Status |
| --- | --- | --- |
| Host B firewall survives physical reboot | Custom nftables table present; independent libvirt tables present; three backup hashes match | Passed |
| Host A firewall survives physical reboot | Custom nftables and legacy tables present; libvirt tables present; five backup hashes match before hook addition | Passed |
| Domain controller autostarts | `virsh dominfo` / `virsh list` show running VM and enabled autostart | Passed |
| Domain controller locally reachable after startup | Host A ICMP and authoritative `research.test` DNS resolution succeeded | Passed |
| Cross-host AD routing after helper reload | Host B ICMP 4/4; DNS answer and LDAP SRV record; TCP connects on 53, 88, 135, 389, 445, 464 and 3268 | Passed from host B only |
| Rule priority after manual hook invocation | Four project FORWARD exceptions before libvirt jumps; NAT exemption before libvirt NAT jump | Passed |
| Hook logger and syntax | Manual hook call succeeded, expected journal entry, `bash -n` passed | Passed |
| Hook and routing backup | Six SHA-256 comparisons and two live-file comparisons passed | Passed |
| **Automatic hook invocation after actual network restart/reboot** | No observation yet | **Pending** |
| **Running Windows guest isolation and domain join** | Windows master still shut down and disconnected | **Pending** |

A transient local domain-controller connectivity failure immediately after boot resolved as the Windows guest completed initialization. No AD or NIC configuration change was needed.

**Performance note:** Four cross-host ICMP replies had 0% loss but variable latency (9–364 ms); this is only a preliminary observation, not a measured network-latency distribution.

## Known limitations and next validation

1. Verify libvirt discovers and automatically executes the network hook on real lifecycle events; manual invocation alone cannot prove this.
2. Recheck rule order after subsequent network restarts and full boot, and test duplicate avoidance.
3. Validate endpoint-to-DC DNS, authentication and port reachability from a *running* guest rather than only from host B.
4. Test prohibited guest egress, guest-to-host access, IPv6 and DNS-mediated indirect egress using safe, non-destructive probes.
5. Capture clock synchronization and wireless-latency distributions before collecting timing-sensitive provenance outcomes.
6. Prepare a recoverable Windows master backup, then generalize/clone and domain-join a first test endpoint.
7. Add Sysmon and Wazuh Windows telemetry only after isolation is demonstrated; retain source-to-event provenance and experimental ground truth separately.

No attack simulation or detection-accuracy result is implied by these network validation checks.
