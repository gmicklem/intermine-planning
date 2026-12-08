This is the announcement text as prepared for 8 December 2026. It was sent by e-mail to the maintainers of the known mines, in the sender's own wording; the developer mailing list was not working. One phrase about lines older than 2.0 is left out of this public copy until the mines on those lines have confirmed that they are patched.

**Subject: InterMine security releases 5.1.1 and 5.0.9: please upgrade your mine**

Dear InterMine community,

Today we publish two security advisories for the InterMine web application, and two releases
that fix both issues: InterMine 5.1.1, and InterMine 5.0.9 for the 5.0 line. Both are on Maven
Central.

**The advisories**

| Advisory | CVE | Severity | What an attacker could do |
|---|---|---|---|
| [GHSA-qwg8-vp66-4q94](https://github.com/intermine/intermine/security/advisories/GHSA-qwg8-vp66-4q94): XML external entity (XXE) injection in InterMine's XML parsing | requested | High | Without an account: read files on the server that the Tomcat user can read (for example database passwords), and make the server send requests to other machines. |
| [GHSA-vmm3-v783-wgpg](https://github.com/intermine/intermine/security/advisories/GHSA-vmm3-v783-wgpg): missing authorisation checks in the web application | requested | Critical | Without an account: take over user accounts, including the administrator's; make any account a superuser; delete or change shared data such as public lists, templates and tags. |

**Who is affected**
Every InterMine mine running **InterMine 5.1.0 or earlier**, including the 5.0 line and older
lines such as 1.8.x. Mines that offer only BlueGenes are affected too, because BlueGenes uses the
same back end.

**What to do**
- **Mines on 5.1.0:** upgrade to **InterMine 5.1.1** (https://github.com/intermine/intermine/releases/tag/intermine-5.1.1). It is 5.1.0 plus
  the two fixes, nothing else. Set `systemProp.imVersion=5.1.1` and `systemProp.bioVersion=5.1.1`
  in your mine's `gradle.properties` (if you have `5.1.+`, just build with
  `--refresh-dependencies`), then rebuild and redeploy the web application. **You do not need to
  rebuild your database.**
- **Mines on the 5.0 line:** upgrade to **InterMine 5.0.9**
  (https://github.com/intermine/intermine/releases/tag/intermine-5.0.9), which is 5.0.8 plus the same two
  fixes: set the version to 5.0.9, rebuild and redeploy the web application. No database
  rebuild.
- **Mines on older versions (for example 1.8.x or 1.3.x):** there is no fixed release for these
  lines. Open an issue at
  https://github.com/intermine/intermine/issues: we have tested patches for 1.8 to 1.8.5 and for 1.3 to 1.3.10, and can
  prepare patches for other versions. Until the patch is deployed, protect your mine with rules
  in the web server in front of Tomcat (the advisories describe them; we can send tested rules
  for nginx, Apache httpd and Tomcat). Versions older than 2.0 need one more rule than the
  advisories list; we send it with the rest.
- **After upgrading:** check the list of superusers, renew the API keys of administrative
  accounts, and check that your public lists and templates are still public.
- **Optional, for every version:** switch off the test pages of the DWR library
  (`/<mine>/dwr/index.html`). Every release so far, including 5.1.1 and 5.0.9, serves them. With
  the fixes they give no extra access, but a public mine does not need them. Mines built from
  InterMine source change `debug` to `false` for the `dwr-invoker` servlet in InterMine's
  `WEB-INF/web.xml`. Mines built from the released files add a few lines to their
  `webapp/build.gradle`. Open an issue (same link) to ask for the short note with the lines and with web server rules
  that do the same. InterMine 5.2.0 and 6.0.0 switch the pages off.
- A mine's own data source that reads files with a DOCTYPE through InterMine's `SAXParser.parse`
  must now call `SAXParser.parseAllowingDoctype` (see the release notes).

The next larger releases, InterMine 5.2.0 and 6.0.0, will include both fixes.

**Credit and thanks**
The XML issue (GHSA-qwg8-vp66-4q94) was reported by **Santosh Kumar Puppala**
(https://github.com/Santoshkumarpuppala). Thank you for the report and for the coordinated
disclosure. The missing authorisation checks (GHSA-vmm3-v783-wgpg) were found by the InterMine
maintainers while fixing the first issue.

We told the maintainers of the InterMine mines we know of two weeks ago, in confidence, and gave
them temporary protection rules. Many thanks to them for protecting their mines in advance and
for keeping the matter confidential.

If you run an InterMine mine and did not hear from us, please upgrade now, and tell us about your
mine (we would like to add it to the InterMine registry, https://registry.intermine.org, so that
we can reach you next time).

Questions: please open an issue at https://github.com/intermine/intermine/issues.

Best wishes,
Gos Micklem, for the InterMine team
