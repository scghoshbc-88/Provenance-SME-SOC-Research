# Final BCIT PIDS research proposal — public project overview

**Academic title:** Application of Provenance-Based Intrusion Detection Systems (PIDS) in Small and Medium Enterprise (SME) Environments Using Real-Time Security Telemetry: A Controlled Quasi-Experimental Comparison  
**Researcher:** Shyamal Ghosh · **Institution:** British Columbia Institute of Technology (BCIT), BTech Cybersecurity and Digital Forensics  
**Course proposal:** FSCT 8611 Graduation Project 1, 1 December 2026  
**Status:** Final **proposal**, not a report of completed experimental findings. Proposed scored work: January–March 2027 (subject to course calendar and readiness).

This is a **public research-facing summary** of the final 61-page BCIT course proposal, not a verbatim reproduction. The original academic document includes student identification and assignment information and is held privately; this repository does not imply institutional endorsement or completed research.

## Research problem and aim

SMEs commonly collect security alerts and operating-system telemetry without the resources to establish which related processes, files, sessions and connections **caused** a multi-stage incident. Whole-system provenance is powerful but can be resource-intensive. The study will test whether **lightweight, deterministic provenance-assisted reconstruction over commodity SOC telemetry** improves investigation compared with conventional SIEM and runtime-event correlation, particularly when event records are missing. The project does **not** claim to build a kernel-level provenance collector or graph neural network.

**Primary question:** To what extent does lightweight, provenance-assisted analysis of live-captured SOC telemetry improve detection, reconstruction and root-cause explanation for multi-stage cyberattacks in an SME-oriented environment compared with conventional SIEM and runtime-security correlation?

## Research questions (RQ1–RQ5)

1. **RQ1 — Detection and reconstruction:** Does provenance-assisted analysis detect more verified steps and reconstruct more verified **directed links** on the **same telemetry**?
2. **RQ2 — Benign activity:** How does normal SME background activity affect false alarms and detection precision?
3. **RQ3 — Incomplete telemetry:** How do 10% and 25% controlled event-loss conditions affect step detection and path completeness?
4. **RQ4 — Latency and overhead:** How do monitoring configuration and event input rate affect detection latency and CPU, memory and storage overhead?
5. **RQ5 — Investigator effort:** Does provenance assistance reduce the time and number of distinct evidence records inspected to correctly identify a root cause in a **single-researcher** structured task?

## Experimental comparison

| Configuration | Decision method | Input fairness |
| --- | --- | --- |
| **A — Conventional SIEM** | Fixed Wazuh endpoint/OS rules and event/timeline correlation | Uses the same retained normalized events; Falco signals inactive |
| **B — SIEM + runtime correlation** | A plus fixed Falco signals and bounded joins keyed by process, host or session | Same retained records |
| **C — Provenance-assisted** | B's evidence plus typed directed dependency graph and bounded rule-based tag propagation | Same retained records and evidence identifiers |

Each configuration may report evidence-supported links. C must distinguish **directly recorded** from **inferred** relationships; a timestamp coincidence alone does not prove causality. The comparison explicitly seeks to isolate reasoning benefit from merely collecting additional sensor events.

## Planned study design

- **Four** predeclared, reversible MITRE ATT&CK-mapped surrogate scenarios: S1 Windows process chain; S2 Windows local dummy-file collection/archive chain; S3 Linux short-lived process and local dummy-file staging; S4 test-canary transfer to a controlled receiver across the isolated laboratory.
- **Five fresh captures per scenario**: **20 mixed runs**, each evaluated under all **nine** within-run combinations of A/B/C and 0%, 10%, 25% induced event loss (**180 mixed-run outputs**).
- **Five benign workload seeds**, each at standard and twice the scheduled activity: **10 additional captures**, with **30 configuration evaluations** at 0% induced loss.
- All runs use independently recorded, verified ground truth, a frozen replay event package, retained native event IDs, evidence-linked output records and integrity manifests. Fixed-seed nested per-source deletion masks provide identical retained inputs to all configurations for each loss level.
- A **0% induced-loss** replay is not necessarily complete telemetry: native gaps and sensor limitations are tracked separately.
- Pilot the capture and scorer, then **freeze** rules, thresholds, seeds, exclusions, VM allocation and scoring specification *before* scored data collection.

### Study flow

```mermaid
flowchart TD
    A["Preflight: boundary, ethics, clock, sensors"] --> B["Pilot and freeze protocol"]
    B --> C["Capture four scenario families + benign controls"]
    C --> D["Independently verify and lock ground truth"]
    C --> E["Archive and normalize source telemetry"]
    E --> F["Apply paired 0%, 10%, 25% seeded loss masks"]
    F --> G["Replay matched A, B, C conditions"]
    G --> H["Lock findings and evidence-backed links"]
    D --> I["Match to truth; score detection and links"]
    H --> I
    I --> J["Paired statistical analysis; report failures/uncertainty"]
```

## Outcomes and inference

The prespecified **primary outcome** is **correctly recovered directed-link completeness at 0% induced loss**, computed as supported, correctly directed and typed links divided by independently verified ground-truth links.

Two **confirmatory**, two-sided **exact paired sign tests** compare **C−A** and **C−B** with Holm correction (familywise α = 0.05); tied differences do not enter the sign-test denominator. Secondary and RQ2–RQ5 comparisons are **exploratory**: step detection, false positives per hour, link precision, sequence and root-cause correctness, capped detection latency, CPU/memory/storage cost, and capped root-cause time/number of evidence records inspected. The proposal specifies paired estimates and 95% bootstrap confidence intervals for exploratory comparisons.

Research conclusions will apply only to the four purposely selected scenarios and this lab configuration. The investigator-effort task is an **operational self-benchmark**, not a general analyst usability study.

## Ethics and evidence safeguards

The laboratory is researcher-owned, with synthetic accounts, dummy objects and reversible surrogate actions. It must exclude employer/customer systems, workplace logs and real personal information. Native evidence and truth ledgers remain in restricted encrypted storage; only sanitized and approved research materials are released. The proposal calls for confirming the ethics/review determination with the supervisor and BCIT before scored data collection when required.

## How the current repository relates to the proposal

| Project artifact | Evidence status |
| --- | --- |
| Linux Audit, Falco and Wazuh feasibility notes and small process-chain graphs | **Preliminary experimental records** already under [01-experiments](../01-experiments/) |
| Windows Server 2025 test AD and synthetic SME identities | **Lab infrastructure implemented** (see [December deployment notes](../02-docs/04-dec-2026-identity-lab.md)) |
| Persistent firewall and cross-host AD connectivity | **Host-side verification observed**; automatic libvirt-hook regression **pending** |
| Running Windows guest isolation, master clone and domain join | **Pending** |
| Full matched A/B/C comparison, ground-truth runs, induced-loss replay and final results | **Planned; not yet conducted** |

The earlier two-edge Linux loss simulation is **not** evidence of comparative PIDS effectiveness under the final 20-run protocol.

## Read next

- [Research notes and methodology navigation](README.md)
- [December identity testbed architecture](../02-docs/04-dec-2026-identity-lab.md)
- [Technical reproduction guide v1.1](../documentation/PIDS_Technical_Reproduction_Guide_v1.1.md)
- [Existing feasibility experiments](../01-experiments/)
- [Backup and evidence handling policy](../documentation/backup-and-recovery-policy.md)

**Source and publication note:** Derived faithfully as a synopsis of *PIDS Assignment 4 Final*, dated 1 December 2026. The full original 61-page course document has **not** been uploaded to this public repository because its academic cover page contains a student identifier. This overview is not an ethics clearance, formal preregistration or published research result. Editorial assistance was used for repository presentation.
