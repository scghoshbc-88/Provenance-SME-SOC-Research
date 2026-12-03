# Provenance-assisted incident investigation in SME environments

This is the laboratory notebook for my ongoing BTech Cybersecurity and Digital Forensics project at the British Columbia Institute of Technology (BCIT).

I am investigating a practical question: **can relationships between processes, files and security events help an analyst reconstruct an incident more reliably than a conventional SIEM timeline?** I am particularly interested in what remains possible when an organization has limited monitoring resources or some telemetry is missing.

The BCIT Graduation Project 1 proposal was finalized on 1 December 2026; the experimental comparisons remain planned. The experiments below are feasibility work, not a completed provenance-based intrusion detection system.

**Research summary.** I am testing whether process and file relationships recovered from ordinary SOC telemetry can help reconstruct incidents in a small-organization setting. Controlled Linux Audit experiments have so far supported a limited process-creation and file-open chain, not an automated detector. The proposed next study compares alert-only investigation, runtime-event correlation, and provenance-assisted reconstruction using common ground truth and deliberately incomplete telemetry. The central unresolved question is whether any improvement comes from causal analysis rather than collecting additional events.

**[Read the final BCIT proposal overview (1 December 2026)](00-research/BCIT-final-proposal-2026-overview.md)** | [Research questions and methodology](00-research/README.md) | [Concept map](00-research/concept-map.txt) | [Related work notes](00-research/related-work.md)

**Technical manuals:** [Reproduction Guide v1.1](documentation/PIDS_Technical_Reproduction_Guide_v1.1.md) · [Recovery Runbook v1.1](documentation/Infrastructure_Recovery_Runbook_v1.1.md) · [Backup policy](documentation/backup-and-recovery-policy.md) · [Version history](documentation/version-history.md). The original DOCX/PDF guides are kept private because they include real lab identifiers.

## December 2026 update — identity and Windows endpoint testbed

A separate two-host KVM identity testbed has been implemented alongside the earlier Linux SIEM experiments. It includes a Windows Server 2025 Active Directory domain (`research.test`) with **65 synthetic, disabled accounts** in six departments, segmented libvirt networks, and a shut-down/disconnected Windows 11 template VM.

During the **1 December 2026** infrastructure validation, both hosts retained their firewall tables across reboot. A libvirt network initialization race changed firewall-rule priority and temporarily prevented cross-host domain-controller connectivity; a position-correcting routing helper restored host-to-DC DNS, LDAP discovery and TCP reachability. A libvirt network lifecycle hook has been manually tested, but **automatic invocation after restart and running-guest isolation remain unverified**.

This is infrastructure engineering toward the research protocol, **not** evidence that Windows provenance telemetry, an incident-reconstruction benchmark or a provenance detector is operating.

[December identity-lab record](02-docs/04-dec-2026-identity-lab.md) · [Development log](development-log/2026-12-01-infrastructure.md) · [Sanitized configuration patterns](infrastructure/README.md) · [Changelog](CHANGELOG.md)

## Laboratory setup

The previously documented October SIEM baseline uses two Ubuntu hosts and a Wazuh virtual machine (version 4.14.9), with controlled Linux telemetry experiments. The December identity-and-endpoint extension is documented separately; the two dated configurations should not be treated as one simultaneously validated deployment.

[Current lab architecture](02-docs/02-home-lab-architecture-map.md) · [Network setup](02-docs/01-network-architecture.md)

## Experiments so far

| Experiment | Question tested | Record |
| --- | --- | --- |
| [01 — Authentication](01-experiments/01-controlled-authentication/README.md) | Can I generate a controlled authentication event and find it in Wazuh? | Controlled event collection |
| [02 — Falco](01-experiments/02-falco-runtime/README.md) | Does Falco observe the selected runtime activity? | Runtime alert |
| [02B — Falco/Wazuh](01-experiments/02b-falco-wazuh-ingestion/README.md) | Can the Falco event be ingested and alerted on by Wazuh? | Integration test |
| [03 — Linux Audit](01-experiments/03-linux-audit-provenance/README.md) | What process and file relationships can I reconstruct from selected audit records? | Partial reconstruction |
| [04 — Process chain](01-experiments/04-process-file-provenance/README.md) | Can I capture process creation as well as execution and file access? | Parent–child–grandchild chain |
| [05 — Cross-sensor process provenance](01-experiments/05-process-chain-provenance/README.md) | Can Audit and Falco corroborate a process chain, and how sensitive is reconstruction to synthetic telemetry loss? | Two-edge baseline and simulation |

### Most recent experiment: 05 (5 November 2026)

A controlled `python3 → sh → id` execution produced two parent-child edges verified by Linux Audit; Falco independently corroborated the `sh → id` edge. A separate Wazuh alert verified ingestion for another execution, not this baseline. A synthetic telemetry-loss analysis (1,000 iterations per condition) reported complete-chain rates of 100%, 90.2% and 70.5% under nominal 0%, 10% and 25% loss. These are simulation outputs from a single two-edge graph, not measured field reliability.

[Experiment 05 record](01-experiments/05-process-chain-provenance/README.md)

### Previous experiment: 04 (4 November 2026)

A controlled Python parent created a child, which created a grandchild. The grandchild opened a test file in write mode. Six selected audit events (serials 1406, 1408, 1409, 1414, 1415 and 1419) support the reconstruction.

![Experiment 04 process and file-access graph](01-experiments/04-process-file-provenance/figures/provenance-04b.svg)

The `clone3` records make this stronger than my earlier Experiment 03F, where the process relationship relied on parent-process identifiers without a captured process-creation event. The `openat` event shows a successful file open with write flags; it does not, by itself, establish a completed write or byte-level information flow.

[Experiment 04 results](01-experiments/04-process-file-provenance/results.md) · [Method](01-experiments/04-process-file-provenance/methodology.md) · [Test script](01-experiments/04-process-file-provenance/scripts/process_chain.py)

## What I am working toward

My proposed study compares three approaches to investigating the same controlled attack scenarios: (A) conventional SIEM analysis, (B) SIEM with runtime-event correlation, and (C) provenance-assisted reconstruction. I plan to repeat comparisons with complete telemetry and controlled loss of approximately 10% and 25% of events.

The important methodological problem is to separate any benefit from **better analysis** from a benefit that comes simply from **collecting more events**. I have not yet run that full comparison; Experiment 05 is a limited process-edge reconstruction and synthetic-loss feasibility test.

[Original research concept (plain text)](00-research/concept-map.txt) · [Research question and proposed study design](00-research/README.md) · [Illustrative SME environment](02-docs/00-sme-reference-architecture.md)

## Repository history and documentation

This independent repository was created on 5 November 2026 by transferring selected, sanitized material from an earlier SIEM/SOC lab repository. Several commits made that day record the transfer and subsequent documentation edits, not the dates on which the experiments were performed. Experiment records identify their own execution dates; for example, Experiment 04 was run on 4 November 2026.

The earlier lab repository is not linked here because it covers a separate engineering project. Original raw evidence is retained outside this public repository. The published figures and selected event identifiers are not a substitute for the complete audit exports, and checksums for those exports have not been published here.

Documentation in this repository has been drafted and edited with AI assistance. The experiments and data collection are my work; I am responsible for checking the technical interpretations, research claims and conclusions.

## Scope of the published material

This is an independent home lab, not a record of a company deployment. I publish selected methods, scripts and diagrams; raw audit exports and screenshots containing local identifiers are not included. Some older experiment notes refer to evidence retained privately, so not every local screenshot is available here.

I welcome technical criticism of the experimental design.
