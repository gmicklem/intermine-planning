# InterMine security fixes, December 2026

This folder is the public record of two security fixes to InterMine and of the releases that carry them.

## What happened

- On 19 November 2026 a security problem in InterMine's XML parsing was reported to the maintainers. While fixing it, the maintainers found a second problem: missing authorisation checks in the web application.
- On 23 November 2026 the maintainers of the InterMine mines we know of were told in confidence. (A mine is a data warehouse built with InterMine, for example FlyMine.)
- On 8 December 2026 two advisories were published on intermine/intermine, together with two releases that fix both problems: InterMine 5.1.1 and InterMine 5.0.9. Both releases are on Maven Central.
- On 9 December 2026 the two live mines run by the maintainers were upgraded: FlyMine to 5.1.1 and HumanMine to 5.0.9.

InterMine 5.1.1 is 5.1.0 plus the two fixes. InterMine 5.0.9 is 5.0.8 plus the same two fixes. Neither needs a database rebuild.

## The advisories

| Advisory | Severity | Found by |
|---|---|---|
| [GHSA-qwg8-vp66-4q94](https://github.com/intermine/intermine/security/advisories/GHSA-qwg8-vp66-4q94): XML external entity injection in InterMine's XML parsing | High | Reported by Santosh Kumar Puppala (https://github.com/Santoshkumarpuppala) |
| [GHSA-vmm3-v783-wgpg](https://github.com/intermine/intermine/security/advisories/GHSA-vmm3-v783-wgpg): missing authorisation checks in the web application | Critical | The InterMine maintainers |

CVE ids (the public catalogue numbers for vulnerabilities) were requested and are not assigned yet.

## Where the fixes are

| Line | Where | Notes |
|---|---|---|
| 5.1 | [InterMine 5.1.1](https://github.com/intermine/intermine/releases/tag/intermine-5.1.1), branch `release/5.1.1-security` on intermine/intermine | On Maven Central. |
| 5.0 | [InterMine 5.0.9](https://github.com/intermine/intermine/releases/tag/intermine-5.0.9), branch `release/5.0.9-security` on intermine/intermine | On Maven Central. |
| development | branch `dev` on intermine/intermine | Both fixes are merged. |
| 5.2.0 (not released yet) | branch `release/5.2.0-candidate` on gmicklem/intermine | The maintenance release that was formerly called 5.1.1 is now 5.2.0. |
| 6.0.0 (not released yet) | branch `maint-2026` on gmicklem/intermine | |
| older than 5.0 | no fixed release | Patches exist for 1.8 to 1.8.5 and for 1.3 to 1.3.10. They are available on request through an issue at https://github.com/intermine/intermine/issues. |

## The documents in this folder

| Document | What it is |
|---|---|
| [ANNOUNCEMENT-2026-12-08.md](ANNOUNCEMENT-2026-12-08.md) | The announcement text as prepared for 8 December 2026: who is affected and what a mine maintainer should do. |
| [RELEASING-via-central-portal.md](RELEASING-via-central-portal.md) | How 5.1.1 and 5.0.9 were published on Maven Central through the Central Portal, and which parts apply again to 5.2.0 and 6.0.0. |
| [UPGRADING-flymine-humanmine-2026-12.md](UPGRADING-flymine-humanmine-2026-12.md) | How FlyMine and HumanMine were upgraded on 9 December 2026, and how to rebuild either again. |

## The private record

The working record is kept in the private repository gmicklem/intermine-security-private (on the owner's Mac at `repos/.sandbox-disk/embargo/im-ct0/`).
It holds the correspondence, the audit and test evidence, and the material for lines older than 5.0.
That material will be published separately when the mines on those lines have confirmed that they are patched.
The README of the private repository is its index.

## Open items

- CVE ids: requested, not assigned yet. GitHub adds them to the advisories itself; add them to this folder and to the announcement when they arrive.
- Pull requests intermine/flymine #12 and intermine/humanmine #13 are open. They switch off the test pages of the DWR library by default. (DWR, Direct Web Remoting, is the library the classic web pages use to call the server from JavaScript.)
- A public bug is still to be filed: the classic pages on 5.1.1 answer 500 to a request that has no `User-Agent` header (a `NullPointerException` in `layout.jsp`).
- The InterMine registry lists `support@intermine.org` as the contact for FlyMine and HumanMine. That address does not deliver. The registry entries need a working address.
