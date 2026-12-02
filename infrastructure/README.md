# Research infrastructure configuration patterns

This directory records **sanitized design patterns**, not a deployable copy of either host's live firewall. The active configuration depends on private address assignments, interface names, libvirt network definitions and host routing.

- [Lifecycle hook example](libvirt-network-hook.example.sh) illustrates the event filter used to trigger re-evaluation of rule priority.
- [Validation checklist](validation-checklist.md) records safe, read-only and non-destructive checks needed before experiments.
- [December 2026 deployment record](../02-docs/04-dec-2026-identity-lab.md) distinguishes passed tests from outstanding tests.

**Do not install these examples directly on a workstation or production network.** Review and parameterize them for a separately isolated test environment. Do not commit secrets, live topology identifiers or unredacted logs. The network hook is documented as manually tested; automatic lifecycle execution remains pending.
