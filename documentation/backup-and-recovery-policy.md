# Backup, confidentiality and restore-validation policy

**Applies to:** Independent PIDS / SME-SOC research laboratory.  
**Status:** Recommended operational policy; **not evidence that cloud or external-drive backup jobs are already configured**.

## Three layers

| Layer | Location | What belongs there | Cadence |
| --- | --- | --- | --- |
| Public research provenance | This GitHub repository | Sanitized source, Markdown manuals, synthetic fixtures, methods, redacted figures, trial manifests | After each **verified** milestone |
| Private encrypted working backup | Encrypted off-host storage with restricted access | Original DOCX/PDF guides, host config snapshots, raw evidence, hashes, AD system-state archive, secrets handled separately | At end of configuration session and before risky change |
| Independent encrypted offline/offsite recovery copy | External SSD or separately administered storage | Encrypted archive of private layer; **quiesced** VM disk/XML/OVMF/vTPM set; README for recovery | Weekly and before destructive changes |

Do not store actual credentials as plaintext inside a backup archive. Keep encryption recovery keys separate from the backup storage. Limit sharing permissions and test restoration rather than trusting successful uploads. GitHub **must not** be used as a VM-image or raw-telemetry backup repository.

## Repository-facing versioning

- Update a dated `development-log/YYYY-MM-DD-*.md` after each successful lab session.
- Update the Markdown reproduction and recovery manuals when a verified milestone changes their instructions.
- Preserve experiment methodology and results in their existing `01-experiments` folder rather than changing historical outcomes.
- Require a status label: **observed / reproduced / planned / not verified**.
- Use small pull requests, human-readable diffs and a changelog entry.
- Keep public files free of private LAN addresses, MAC/UUIDs, account exports, tokens, ISO/product keys, VM disks, private SSH materials and unredacted logs.
- Store the private-original file hash and version number in the private archive manifest, not a public inventory of sensitive filenames.

## Private snapshot checklist

1. Determine scope (host configuration, VM image, AD system state, raw evidence).
2. Stop or quiesce affected VMs where appropriate. Never `cp` an actively changing QCOW2 image as a reliable recovery backup.
3. Include inactive VM XML, network XML and storage configuration; note where UEFI NVRAM and virtual TPM state reside.
4. Run an AD-aware system-state backup for the domain controller using an approved Windows Server method.
5. Store a time-stamped `SHA256SUMS` plus a version manifest containing OS, KVM/libvirt version, network policy revision and Git commit.
6. Encrypt and copy off-host using a backup solution with retention and integrity checks.
7. Confirm you can decrypt and **restore an isolated test copy** without affecting the live `research.test` forest.

## Recovery testing

Quarterly: restore a representative config snapshot and confirm checksum verification.  
Before each experimental phase: test recovery of a disposable client VM from its complete disk/XML/OVMF/vTPM backup.  
Periodically: follow an isolated AD recovery plan and verify SYSVOL, DNS, Kerberos and identities without connecting the restored forest to the live lab simultaneously.

## Open deployment items

- A private encrypted backup destination and retention system still need to be configured and verified.
- Actual full recoverable master/DC backups have **not** been recorded as completed.
- No unattended encrypted backup job has been established by this documentation update.
