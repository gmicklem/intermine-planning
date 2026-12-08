---
name: next-session-handover
description: "Hand-over at 9 Dec 2026: security releases 5.1.1/5.0.9 published, maintenance line renumbered 5.2.0, sandbox being recreated; where to start and what stays private"
metadata:
  node_type: memory
  type: project
  originSessionId: 4a5dfd40-235f-41b4-836b-f053a6320785
  modified: 2026-12-08T23:54:06.052Z
---

**State at 9 Dec 2026 (LOG.md checkpoints 33 and 34).** Gos is recreating the sandbox with more memory.
Start from `/Users/gos/claude_projects/update_intermine_planning/repos/RESTART.md` (on the host mount;
restore steps, services, state). The home backup is
`repos/.sandbox-disk/sandbox-home-backup-2026-11-24/` (refreshed 9 Dec despite the folder name).

**Security item im-ct0 is PUBLISHED (8 Dec 2026).** Advisories GHSA-qwg8-vp66-4q94 and
GHSA-vmm3-v783-wgpg; InterMine 5.1.1 and 5.0.9 on Maven Central; both fixes in intermine/intermine `dev`,
in gmicklem/intermine `maint-2026` and `release/5.2.0-candidate` (the maintenance release formerly called
5.1.1 is now 5.2.0; the old branch name no longer exists). FlyMine 5.1.1 and HumanMine 5.0.9 since 9 Dec.
Public record: intermine-planning `docs/security_fixes/`. Open pull requests intermine/flymine 12 and
intermine/humanmine 13 (Gos merges).

**Still private, on purpose.** The working record is `repos/.sandbox-disk/embargo/im-ct0/` (checkout of
the PRIVATE repository gmicklem/intermine-security-private; its README is the index). Material for lines
older than 5.0 stays private until those mines confirm they are patched: do not write its details in
any public file (planning repo, forks, these notes). `un-REDACTING.md` there has the steps for when that
day comes; the dashboard redaction list stays in force until then. Gos's one-off permission to push to
intermine/* for this item ENDED on 8 Dec: the standing rule (gmicklem/* only, ask first for anything
on intermine/*) is back in full.

**Waiting on others:** CVE ids from GitHub (requested, none yet); confirmations from mines on old lines.
**Waiting on Gos:** superuser look on both live mines; merging the two pull requests.
**Left for later (Gos, 8 Dec):** the Sequence Ontology path fix is on `maint-2026` only, not on the
5.2.0 line.

**HumanMine testbed (epic im-9n4), unchanged since 24 Nov:** queue im-9n4.53, .51, .58; waiting on Gos:
citations for PANTHER, NCBI Gene, ClinVar, gene-to-PubMed; the DepMap decision. The ut demo (6.0.0,
port 18090) is rebuilt with `repos/.sandbox-disk/rdfc2im/drive-ut-main.sh` + `fb-env-ut-main.sh`
(about 25 min); its InterMine source can now be plain `maint-2026`, which contains the fixes.

**Why:** hand-over point for the next orchestrator session in a new sandbox. **How to apply:** read
RESTART.md, then LOG.md checkpoints 31 to 34, then the private README and ORCHESTRATOR-NOTES.md (last
sections). Related: [[intermine-maintenance-sprint]], [[worker-permission-prompt-hang]],
[[gos-working-preferences]], [[sandbox-environment-notes]].
