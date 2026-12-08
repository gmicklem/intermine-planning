# Publishing an InterMine release on Maven Central through the Central Portal

This is how InterMine 5.1.1 and 5.0.9 were published, and how to do it again for 5.2.0 and 6.0.0.

**Read this first.** 5.1.1 and 5.0.9 were built exactly as 5.1.0 was: with Gradle 4.9 (the wrappers in the source tree), JDK 8 and Gradle's old `maven` plugin (`install uploadArchives`).
The 5.2.0 and 6.0.0 lines do not build that way.
They have their own publishing set-up, described in `docs/RELEASING.md` on the branches `release/5.2.0-candidate` and `maint-2026` of https://github.com/gmicklem/intermine.
That file covers: what the build publishes (the `maven-publish` and `signing` plugins, and a `centralBundle` task that writes one signed bundle zip per build), the one-time set-up with the key and the token in environment variables, the version bump, the changelog and tag, the local build and its verification, the release of 5.2.0 (Gradle 6.9.4) and of 6.0.0 (Gradle 8.14) by uploading the bundles to the Portal, the steps after a release, and troubleshooting.
For 5.2.0 and 6.0.0 follow that file for sections 3 to 6 below.
Sections 1, 2, 7, 8, 10 and 11 below apply to every line: the key, the account, publishing or dropping a deployment, verifying, the validation rules and the clean-up time.
Sections 3 to 6 and 9 are needed again only for another release from the 5.1 or 5.0 line.

Terms used here:

- **Maven Central** is the public repository from which a mine's build downloads the InterMine jars.
- The **Central Portal** (https://central.sonatype.com) is Sonatype's service for publishing to Maven Central. It replaced the old OSSRH service (`s01.oss.sonatype.org`), which was shut down on 30 June 2025.
- The **OSSRH staging API** is a compatibility service of the Portal. It accepts uploads in the old OSSRH way, so an old build can publish without a change to its plugins.
- A **namespace** is the group id a Portal account may publish under. For InterMine it is `org.intermine`.
- A **deployment** is one set of uploaded files in the Portal. It is validated first and published afterwards.
- An **artefact** is one published unit, for example `intermine-api`: a jar or war with its POM, sources jar and javadoc jar.

## What happened

- 20 November 2026: both releases were built, signed, uploaded and handed over to the Portal. Both deployments were validated with no errors and no warnings. They then waited in the Portal, unpublished.
- 8 December 2026: both deployments were published. They reached the state PUBLISHED and were downloadable from repo1.maven.org within minutes.

| Release | Built from | Components in the deployment | Artefact files |
|---|---|---|---|
| 5.1.1 | `release/5.1.1-security` (tag `intermine-5.1.0` plus the fixes, the version change, the release notes and the address change of section 4) | 76 | 307, each with `.asc`, `.md5` and `.sha1` |
| 5.0.9 | `release/5.0.9-security` (tag `intermine-5.0.8` plus the same) | 75 | 303, each with `.asc`, `.md5` and `.sha1` |

5.0.9 has one component fewer because `bio-postprocess-create-R2RML-mapping` is new in 5.1.0.
The Portal lists two more package addresses than components for each release, because each of the two web applications is listed once as a jar and once as a war.
The file sets are the same as those of 5.1.0 and 5.0.8 on Maven Central.
Gradle 4.9's old `maven` plugin works with the staging service unchanged: no build file needed a change apart from the two addresses.

## 0. Tag

```bash
git switch release/5.1.1-security
git tag -s intermine-5.1.1 -m "InterMine 5.1.1 (security release)"   # or -a without a signing key
```

For a security release, push the branch and the tag only when the advisories are published.
Tag the commit that the published deployment was built from.

## 1. GPG key (once)

Central checks every `.asc` signature file against a public key on a public key server.

```bash
gpg --full-generate-key                      # RSA, 4096 bits, an expiry you will renew, a real name, an address you read
gpg --list-secret-keys --keyid-format short  # "sec rsa4096/ABCD1234 ...": ABCD1234 is the short key id
gpg --keyserver keyserver.ubuntu.com --send-keys <FULL-FINGERPRINT>
gpg --keyserver keys.openpgp.org --send-keys <FULL-FINGERPRINT>   # then confirm the e-mail it sends, or the
                                                                  # key is published without its user id
gpg --keyserver keyserver.ubuntu.com --recv-keys <FULL-FINGERPRINT>   # check it is there (may take minutes)
# Gradle 4.9 reads only the old secret keyring format; GnuPG 2.1 and later keep keys elsewhere, so export one:
gpg --export-secret-keys -o ~/.gnupg/secring.gpg <FULL-FINGERPRINT>
chmod 600 ~/.gnupg/secring.gpg
```

Keep a revocation certificate somewhere safe (GnuPG writes one to `~/.gnupg/openpgp-revocs.d/`).

The key used for 5.1.1 and 5.0.9 is the InterMine release key:
fingerprint `E725F092CFC8B927F51DE49E10BC4AADF69E0505`, user id "InterMine Release Signing Key <info@intermine.org>", RSA 4096.
It is a primary key with no subkeys, and it signs directly: Central requires signatures made by the primary key.
On 20 November 2026 keys.openpgp.org served it by fingerprint with its user id; keyserver.ubuntu.com and pgp.mit.edu did not have it.
One supported key server is enough: the Portal validated every signature.

The export to `secring.gpg` is needed only for Gradle 4.9. The newer lines read the key from an environment variable (see `docs/RELEASING.md`).

## 2. Central Portal account, namespace and user token (once)

1. Log in at https://central.sonatype.com. Accounts of the old OSSRH service were moved to the Portal in 2025. If the old login does not work, create an account and ask Central support to attach it to the `org.intermine` namespace, which already exists from the OSSRH years.
2. Under Publishing > Namespaces, `org.intermine` must be listed and verified. If it is not, verification is a DNS TXT record on intermine.org (the Portal shows the value), or a support ticket for an existing namespace. This can take days: start it first. If it does not arrive in time, use the fallback in section 9.
3. Under Account > Generate User Token you get a token user name and a token password. They are what the old build calls `ossrhUsername` and `ossrhPassword`. Treat both as secrets. A token can have an expiry date: check it before a release.

Keep the token and the key's passphrase in a secrets folder outside every repository.

## 3. `~/.gradle/gradle.properties` of the person releasing (never committed)

```properties
ossrhUsername=<Portal token user name>
ossrhPassword=<Portal token password>
signing.keyId=ABCD1234
signing.password=<passphrase of the key>
signing.secretKeyRingFile=/home/<you>/.gnupg/secring.gpg
```

The builds' own `gradle.properties` files have `ossrhUsername=` and `ossrhPassword=` lines with empty values.
They are only there so that `install` works without credentials.
The values in `~/.gradle/gradle.properties` take precedence over them.

Give the file mode 600, and delete it when the release is done if the machine is shared.

## 4. Point the uploads at the Portal

5.1.0 and 5.0.8 name `s01.oss.sonatype.org`, which no longer exists.
The branches `release/5.1.1-security` and `release/5.0.9-security` already carry the change, as the commit "Publish through the Central Portal's OSSRH staging API" (5 files, 10 lines).
An older tag needs the same change:

- The release repository `https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/` becomes `https://ossrh-staging-api.central.sonatype.com/service/local/staging/deploy/maven2/`. The upload protocol is the same. The Portal user token is the user name and password.
- The snapshot repository becomes `https://central.sonatype.com/repository/maven-snapshots/`. A release does not use it. Snapshots also have to be enabled for the namespace in the Portal.

The files are `plugin/build.gradle`, `intermine/build.gradle`, `bio/build.gradle`, `bio/sources/build.gradle` and `bio/postprocess/build.gradle`.
Nothing else changes: signing, POM metadata and the set of artefacts stay as they were for 5.1.0.

Sonatype's page for this service is https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/ . The addresses and calls in this document were checked against it on 19 November 2026.

## 5. Build, sign and upload, in the order 5.1.0 used

Use JDK 8 and a UTF-8 locale (javadoc fails on non-ASCII source under an ASCII locale), from a clean checkout of the tag.
`install` comes first in each build because the later builds resolve the earlier builds' new jars from `~/.m2`: they are not on Central yet.

```bash
git clone https://github.com/intermine/intermine.git && cd intermine && git checkout intermine-5.1.1
export JAVA_HOME=/path/to/jdk8 PATH=/path/to/jdk8/bin:$PATH
export LANG=C.UTF-8 LC_ALL=C.UTF-8
(cd plugin          && ./gradlew --no-daemon clean install uploadArchives) &&
(cd intermine       && ./gradlew --no-daemon clean install uploadArchives) &&
(cd bio             && ./gradlew --no-daemon clean install uploadArchives) &&
(cd bio/sources     && ./gradlew --no-daemon clean install uploadArchives) &&
(cd bio/postprocess && ./gradlew --no-daemon clean install uploadArchives)
```

For 5.0.9 the commands are the same with `intermine-5.0.9`.

Before the first real upload, check that signing works: `(cd plugin && ./gradlew --no-daemon signArchives)` must leave `plugin/build/libs/*.asc`.
`signing.required` in these builds is never true, so a missing key would upload unsigned files, which the Portal then rejects.

Run all five uploads from the same machine and network.
The staging service groups the uploads of one IP address and one token into one staging repository.

The builds print nothing per uploaded file without `--info`. Judge success by the exit code and by the search endpoint of section 6.

Run the test suite before uploading, not after. Note that one test step (Torque's `buildUnitTestDB` in `bio/postprocess`) fetches a DTD file from db.apache.org, so the build machine needs internet access for the tests; that fetch failed once with an HTTP 500 from the remote server and passed when run again. `install` and `uploadArchives` do not need it.

## 6. Hand the staged files to the Portal

```bash
TOKEN=$(printf '%s:%s' '<token user name>' '<token password>' | base64 | tr -d '\n')
curl -sS -X POST -H "Authorization: Bearer $TOKEN" \
  "https://ossrh-staging-api.central.sonatype.com/manual/upload/defaultRepository/org.intermine?publishing_type=user_managed"
```

`publishing_type=user_managed` is the default. It makes a deployment that is validated and then waits for you.
`automatic` would publish as soon as the deployment validates: do not use it for a release that has to wait for a date.
Run the call from the same IP address as the uploads.

Do not put the token on a command line on a shared machine. Write the header into a curl `--config` file with mode 600 in the secrets folder, and call `curl --config <file>`.

What the service answers (seen on 20 November 2026):

- Search: `GET https://ossrh-staging-api.central.sonatype.com/manual/search/repositories?ip=any&profile_id=org.intermine` with the same Bearer header.
  It answers `{"repositories":[]}` when nothing is staged.
  After the first build's upload it lists one repository with `"state":"open"` and `"portal_deployment_id":null`.
  All five builds land in this one repository.
  The repository key contains the token user name: never paste it anywhere public.
- The hand-over POST answers HTTP 200 with an empty body. It took about 3 minutes, because it returns after validation.
  The deployment id is then in the search answer: `"state":"closed","portal_deployment_id":"<id>"`.
- Status: `POST https://central.sonatype.com/api/v1/publisher/status?id=<id>` with the same Bearer header.
  The answer names the deployment ("org.intermine (via OSSRH Staging API)"), gives `"deploymentState":"VALIDATED"`, lists the package addresses (`pkg:maven/org.intermine/plugin@5.1.1` and so on), and gives `errors` and `warnings`.
  Both deployments were already VALIDATED at the first status call, seconds after the POST returned.
- A second release from the same IP address reuses the same repository key.
  After the 5.1.1 hand-over, the 5.0.9 uploads reopened that repository, and the search answer showed `"state":"open"` with the old deployment id until the next hand-over.
  The 5.0.9 deployment nevertheless contained only 5.0.9 components, and the 5.1.1 deployment stayed unchanged.
  So: upload and hand over one release completely before uploading the next.

## 7. Publish, or drop

Open https://central.sonatype.com/publishing/deployments . The deployment must say VALIDATED. It lists every component (76 for 5.1.1, 75 for 5.0.9).
Check that it contains `plugin` and the `intermine-*` and `bio-*` artefacts. Then press **Publish**.

Publishing cannot be undone. A version on Maven Central can never be replaced or removed.

Two deployments made through the staging API have the same name. Tell them apart by the deployment id or by the version in the component list.

If a release branch changes after the upload, drop the deployment and upload again (sections 5 and 6). What is published must be what is tagged.

Instead of the web page, the API call is `POST https://central.sonatype.com/api/v1/publisher/deployment/<id>` with the Bearer header. Sonatype documents the answer as HTTP 204; the state then goes to PUBLISHING and to PUBLISHED.

To drop a deployment instead: the Drop button on the same page, or `DELETE https://central.sonatype.com/api/v1/publisher/deployment/<id>` (only in the states VALIDATED or FAILED; HTTP 204).
If validation fails (a missing signature, an unknown key, a missing POM field): drop, fix, and upload again from section 5.

A staging repository that was never handed over, for example after a failed build, is dropped with `DELETE https://ossrh-staging-api.central.sonatype.com/manual/drop/repository/<key>`.
Dropping in one service does not drop in the other.

## 8. Verify

1. After PUBLISHED, look at `https://repo1.maven.org/maven2/org/intermine/plugin/5.1.1/`, `.../intermine-webapp/5.1.1/` (war, `-classes`, `-sources`, `-javadoc`, pom, and the `.asc` files) and `.../bio-webapp/5.1.1/`. Sonatype says this can take from minutes to an hour. On 8 December 2026 it took minutes.
2. Check one signature. Download the jar, then:

   ```bash
   curl -s https://repo1.maven.org/maven2/org/intermine/intermine-model/5.1.1/intermine-model-5.1.1.jar.asc | gpg --verify - intermine-model-5.1.1.jar
   ```

3. Build a mine (biotestmine or your own) with `systemProp.imVersion=5.1.1` and `systemProp.bioVersion=5.1.1` and an empty `~/.m2` (or `-Dmaven.repo.local=/tmp/empty`). `./gradlew --refresh-dependencies clean :dbmodel:jar :webapp:war` must resolve everything from Central.
4. Publish the GitHub release of the tag with the entry from RELEASE_NOTES. For a security release, publish the advisories after that.

## 9. Fallback: build from source

Use this if the namespace or the Portal is not ready in time. Publish the tag as a GitHub release, with these instructions for mine maintainers.
They were checked for both releases: `install` of the five builds in this order into an empty local Maven repository succeeds and gives the full set of artefacts (76 for 5.1.1, 75 for 5.0.9), and the testmine in the InterMine repository builds against it.

```bash
# JDK 8 (as for 5.1.0), git, about 2 GB of disk; no database is needed for this step
git clone https://github.com/intermine/intermine.git
cd intermine
git checkout intermine-5.1.1            # or intermine-5.0.9
export LANG=C.UTF-8 LC_ALL=C.UTF-8     # javadoc needs a UTF-8 locale
(cd plugin          && ./gradlew install)
(cd intermine       && ./gradlew install)
(cd bio             && ./gradlew install)
(cd bio/sources     && ./gradlew install)   # only if your mine uses InterMine's bio sources
(cd bio/postprocess && ./gradlew install)   # only if your mine runs InterMine's postprocesses
```

This puts `org.intermine:*:5.1.1` into `~/.m2/repository` of the user that builds the mine. Then, in the mine:

1. In `gradle.properties`, write `systemProp.imVersion=5.1.1` and `systemProp.bioVersion=5.1.1` (or `5.0.9` twice).
2. Check that the mine's `build.gradle` lists `mavenLocal()` in both `buildscript { repositories }` and the projects' `repositories` block. The standard mine template does. Put it first.
3. Rebuild and redeploy the web application: `./gradlew clean`, then `./gradlew cargoRedeployRemote` (or your usual way of deploying the war). No database rebuild is needed.
4. Check that `https://<your-mine>/<mine>/service/version/intermine` answers `5.1.1` (or `5.0.9`).

When the Portal is ready, publish the same tag as in sections 4 to 8. Mines then drop the local install.

This fallback was not needed in December 2026.

## 10. Measured times

All times are from 20 November 2026, on an arm64 machine with 4 Gradle workers.

| Step | plugin | intermine | bio | bio/sources | bio/postprocess | Total |
|---|---|---|---|---|---|---|
| `clean install uploadArchives` to the Portal (5.1.1) | 22 s | 178 s | 96 s | 711 s | 219 s | about 20 minutes |
| The same with the upload directed to a local folder (5.1.1) | 8 s | 48 s | 30 s | 194 s | 51 s | about 5.5 minutes |
| `install` only (5.0.9) | 5 s | 24 s | 17 s | 116 s | 20 s | about 3 minutes |

Most of the upload time is the transfer of each file and its `.asc`, `.md5` and `.sha1` one by one.
The hand-over POST took about 3 minutes for each release.
One release, from the first upload to VALIDATED, took about 25 minutes. Two releases one after the other took about 50 minutes.

## 11. Validation rules, and how long a deployment may wait

The rules as Sonatype documents them (read on 20 November 2026 at https://central.sonatype.org/publish/requirements/ and https://central.sonatype.org/publish/requirements/gpg/):

- Every POM has groupId, artifactId, version (not a `-SNAPSHOT`) and, unless it is a jar, packaging.
- Every POM has name, description and url, at least one licence, the developers, and the scm fields connection, developerConnection and url.
- Every artefact that is not a bare POM has a `-sources.jar` and a `-javadoc.jar`. Placeholder jars are allowed.
- Every file has an `.asc` signature made by the primary key. The public key is on keyserver.ubuntu.com, keys.openpgp.org or pgp.mit.edu.
- Every file has `.md5` and `.sha1` checksum files. `.sha256` and `.sha512` are optional.

Gradle 4.9 also writes `.asc.md5` and `.asc.sha1` files. The Portal does not require them and accepted them; 5.1.0 has them too.

The Portal removes deployments older than 90 days. Sonatype's page https://central.sonatype.org/faq/what-happened-to-my-deployments/ says: "As of October 25th 2024 we enabled cleaning up of Deployments older then 90 days."
It does not say whether this depends on the state of the deployment.
So a validated deployment can wait for weeks, as these two did for 18 days, but not for a quarter.
Check on the morning of publication that it still says VALIDATED. If it has gone, upload again.

## 12. What a mine on 5.1.0 or 5.0.x changes

A mine names the InterMine version in one file, `gradle.properties`, in two lines: `systemProp.imVersion` and `systemProp.bioVersion`.
Both are needed.
The plugin and the `intermine-*` artefacts follow `imVersion`. The mine's `buildscript` block resolves `org.intermine:plugin:<imVersion>`, so there is no separate plugin version to change.
`bio-core`, `bio-model`, `bio-webapp` and every bio source in `project.xml` without its own `version=` follow `bioVersion`.

How the value behaves:

- `5.0.+` picks up 5.0.9 by itself. Gradle resolves `5.0.+` to the highest 5.0.x it can see. HumanMine has `5.0.+`.
- `5.1.+` picks up 5.1.1 the same way, and never 5.0.9. FlyMine has `5.1.+`.
- An exact version such as `5.0.8` or `5.1.0` must be edited.
- Gradle caches the answer for a `+` version for 24 hours. Build with `--refresh-dependencies` to be sure, then check that `/service/version/intermine` gives the new version.
- With the build-from-source fallback of section 9, name the version exactly. A `+` version together with `mavenLocal()` should also find the locally installed release, but that was not tested.

Only the web application has to be rebuilt and redeployed. No database rebuild is needed.

A bio source that a mine pins to an older version in `project.xml` (HumanMine pins several to `version="4.3.0"`) stays an old jar and runs on the new parser at the next database build.
The new parser refuses any DOCTYPE unless the source calls `SAXParser.parseAllowingDoctype` (see the release notes).
Whether any pinned source reads such a file was not checked. It matters only for the next database build, not for redeploying the web application.
