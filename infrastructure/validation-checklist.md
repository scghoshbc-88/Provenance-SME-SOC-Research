# Infrastructure validation checklist (research lab)

This checklist is a **protocol**, not a claim that every step has passed. Refer to the [dated evidence record](../02-docs/04-dec-2026-identity-lab.md).

| Test | Method | Status, 1 Dec 2026 |
| --- | --- | --- |
| Firewall tables present after reboot | `nft list tables` | Passed on two physical hosts |
| iptables/libvirt chain ordering | `iptables -L FORWARD -n -v --line-numbers` and `iptables -t nat -L POSTROUTING -n -v --line-numbers` | Passed **after manual position correction** |
| Config integrity after reboot | `sha256sum -c SHA256SUMS`; `cmp` against backed-up files | Passed locally |
| Domain controller running and autostart enabled | `virsh list --all`; `virsh dominfo <LAB_DC_VM>` | Passed |
| Local identity DNS | `dig @<LAB_DC_IP> research.test` | Passed |
| Host-to-DC diagnostic reachability | `ping`, `dig` and TCP connection probes on allowed AD ports | Passed from host B |
| Lifecycle hook fires *automatically* | Restart test network under planned maintenance; inspect hook journal | Pending |
| Routing priority preserved after libvirt restart | Compare chains before/after lifecycle event | Pending |
| Windows guest is limited to explicitly approved destinations | Test from running disposable Windows guest | Pending |
| Windows guest IPv6 and DNS indirect egress | Non-destructive isolated-network tests | Pending |
| Domain authentication and Sysmon collection | Guest domain join and event validation | Pending |

## Safe reproducibility practices

- Back up files *before* modifying nftables, systemd units, libvirt hooks or routing exceptions.
- Never use an unconditional `flush ruleset` in a mixed libvirt/nftables environment.
- Confirm which host a command targets before running it.
- Use a maintenance window for virtual-network restarts; they can disconnect VMs and affect the domain controller.
- Test both positive connectivity and negative isolation assertions.
- Keep raw packet traces, private addresses, authentication material and machine identifiers off the public repository.
- Record timestamps, topology versions, software versions, executed commands and discrepancies when running comparative experiments.
