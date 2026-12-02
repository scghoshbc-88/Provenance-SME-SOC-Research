# Development log — 1 December 2026

**Workstream:** Independent SME identity and Windows endpoint testbed for provenance-assisted investigation.  
**Evidence basis:** Operator console output from both Ubuntu KVM hosts during the session.

## Objective

Prepare resilient, segmented, cross-host identity services before Windows endpoint cloning and provenance telemetry experiments.

## Work completed

1. Inspected both physical hosts, routes, VM networks and security service startup states.
2. Replaced an unsafe legacy nftables full-ruleset flush pattern with a dedicated table-level replacement and stop operation, preserving libvirt-managed tables.
3. Installed custom per-host nftables tables with higher-priority isolated-bridge input and forwarding restrictions; added established/related input exceptions following diagnostic failure.
4. Installed a persistent host A AD routing service and configured libvirt firewall service dependencies.
5. Conducted controlled host reboots. Host B retained its firewall configuration and backed-up integrity checks.
6. Host A's identity VM autostarted and became reachable locally after Windows initialized; firewall tables and five configuration hashes survived.
7. Diagnosed cross-host AD traffic refusal on host A: libvirt had placed FORWARD and NAT jumps ahead of the project rules.
8. Replaced rule presence-only logic with delete-and-reinsert logic; manually reloaded the systemd routing service.
9. From host B, verified four ICMP replies, authoritative identity DNS, LDAP service discovery, and successful TCP connection probes on seven AD ports.
10. Installed a libvirt network lifecycle hook, manually exercised it, checked logger output and confirmed expected rule precedence.
11. Backed up the revised routing helper and hook; six SHA-256 checks passed.

## Regression found

A systemd `After=libvirtd.service` dependency alone did not guarantee initialization ordering for libvirt-managed networks. The initial rule-existence check also failed to enforce precedence. Both findings inform the reproducibility protocol; they are not provenance detection outcomes.

## Outstanding

- Automatic hook invocation on actual libvirt lifecycle event.
- Forward/NAT rule order after another host/network restart.
- Running Windows guest isolation, egress restrictions and DNS path tests.
- Windows master backup, Sysprep and first cloned domain-joined endpoint.
- Sysmon/Wazuh Windows telemetry validation, time sync and ground-truth collection.

## Publication boundary

This log contains no private IP addresses, physical MAC addresses, VM UUIDs, employee data or credentials. It represents an independent research lab, not an employer or customer deployment. Original detailed command output and snapshots remain local.
