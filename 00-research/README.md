# Research question and proposed evaluation

**Final course proposal title (1 December 2026):** Application of Provenance-Based Intrusion Detection in SME Environments Using Real-Time SOC Telemetry

This work is part of my ongoing undergraduate BTech Cybersecurity and Digital Forensics project at BCIT. 

## Question

To what extent can provenance-assisted reconstruction help identify and explain multi-stage attacks using telemetry available to a resource-constrained SME, compared with conventional SIEM and runtime-event correlation?

The emphasis is on "investigative value", i.e., which relationships are supported by evidence, which are only temporal associations, and how an analyst's reconstruction changes when events are missing.

## Literature review and current scope

[Selected related-work notes](related-work.md) record the papers I am using to sharpen the experimental comparison. They are a working reading guide, not a complete literature review.

The final BCIT course proposal (1 December 2026) includes a thematic literature review and methodological appendices. The complete course submission is retained privately; see the [public final-proposal overview](BCIT-final-proposal-2026-overview.md) for the final RQ1–RQ5 wording, experimental conditions, trial counts, primary outcome and statistical plan.

## Final proposal: planned comparison

| Configuration | Analysis |
| --- | --- |
| A | Conventional Wazuh/Sysmon SIEM events and alerts |
| B | SIEM plus Falco runtime-event correlation |
| C | Evidence-supported provenance graph reconstruction and lightweight tag propagation |

I intend to evaluate each configuration against the same ground-truth scenarios, first with complete telemetry and then with controlled event loss of approximately 10% and 25%. The **final proposal** specifies four benign surrogate scenarios: Windows process chain, Windows local data collection/archive, Linux runtime process/file staging, and controlled cross-host canary transfer.

The prespecified primary outcome is **verified directed-link completeness at 0% induced loss**. Other measures include step detection, link precision, false positives, root-cause correctness, investigator time and computational overhead. These remain **planned measurements**, not results.

A challenge I need to resolve in the protocol is fairness: if configuration C receives richer events than A, an observed improvement might reflect sensor coverage rather than provenance reasoning. Event selection, missing-data sampling, edge confidence and ground-truth annotation therefore need explicit definitions.

## What the lab currently supports

The [experiment notebook](../README.md#experiments-so-far) records Wazuh event collection, Falco integration, and two Linux Audit reconstruction tests. [Experiment 04](../01-experiments/04-process-file-provenance/results.md) captured two process-creation events, three executions and a write-mode file open in a controlled Python process chain.

That establishes a limited reconstruction example. It does not show detection improvement, a completed attack reconstruction benchmark, or an automated PIDS.


