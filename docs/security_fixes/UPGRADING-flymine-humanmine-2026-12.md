# Upgrading FlyMine and HumanMine to the security releases, December 2026

This is how FlyMine and HumanMine were upgraded on 9 December 2026, and how to rebuild either again.
FlyMine went from InterMine 5.1.0 to 5.1.1. HumanMine went from 5.0.8 to 5.0.9.
Both releases come from Maven Central. Only the web application is rebuilt and redeployed. The database is not touched.

The commands below are written for FlyMine. The section "HumanMine" lists what differs.
Do one mine completely, then the other.

## The server's layout

Both mines run from the `docker_template` set-up: one folder per mine, with a `Makefile` and a `docker-compose.yml`.

| What | FlyMine | HumanMine |
|---|---|---|
| Mine folder on the server | `~/intermine/docker/flymine` | `~/intermine/docker/humanmine` |
| Mine source, seen from the host | `data/flymine/flymine` | `data/humanmine/humanmine` |
| Mine source, inside the builder shell | `~/flymine/flymine` | `~/humanmine/humanmine` |
| Properties file | `data/properties.intermine/flymine.properties` | `data/properties.intermine/humanmine.properties` |
| Tomcat container and WAR | `flymine_tomcat`, `flymine.war` | `humanmine_tomcat`, `humanmine.war` |
| Version pin in `gradle.properties` | `5.1.+` | `5.0.+` |

Things to know before starting:

- `make shell` opens the builder shell. It runs `docker-compose run --rm intermine_builder`, so every call is a new, separate container. Run host commands (`make`, `docker-compose`, `docker cp`) from the host prompt, not from inside it.
- The properties file has `webapp.deploy.url=http://tomcat:8080` and `webapp.path=flymine`. `./gradlew cargoRedeployRemote` from the builder shell therefore deploys to the running Tomcat.
- Tomcat keeps its `webapps` folder in the Docker volume `tomcat`.
- The Tomcat container has neither curl nor wget. Run checks from the host or from your own machine.
- Routing: nginx (the web server in front of Tomcat) sends only `/flymine/service`, `/flymine/model` and `/flymine/webservice` to the mine. Everything else under `/flymine/` goes to BlueGenes, the newer user interface. The classic pages, which are the older JSP interface served by the mine's own web application, are under `/query`, for example `https://www.flymine.org/query/begin.do`. A check of a classic page must therefore use `/query/`. With `/flymine/` BlueGenes answers and the mine is never asked.
- Links inside the classic pages lead to `/flymine/...` and therefore to a BlueGenes "page not found". That was so before the upgrade and is not caused by it.
- `nginx/nginx.conf` is a fragment that is included inside `http { }`. It cannot be tested by itself; see "The temporary web server rules" below.
- The server's git is old and has no `-C` option. Change into the folder first: `cd data/flymine/flymine && git status`.

### The source copies and their local changes

Both source copies are git checkouts of the official repositories on `master` (intermine/flymine at `a507ed8`, intermine/humanmine at `afdd8e9`, as seen on 9 December 2026).
Each has a few changes that exist only on the server:

- one line in `dbmodel/resources/keyword_search.properties`;
- one line in `dbmodel/resources/objectstoresummary.config.properties`;
- the DWR block of step 4 at the end of `webapp/build.gradle`;
- on FlyMine, one untracked logo image under `webapp/src/main/webapp/model/images/`.

Patch files of the tracked changes are kept on the server in `~/intermine/docker/local-changes/`.

The DWR block is proposed to the official repositories as pull requests intermine/flymine #12 and intermine/humanmine #13, from the branch `dwr-debug-off` of the gmicklem forks. It is also on the forks' `master`.
After the pull requests are merged, do this in each server copy:

```bash
cd ~/intermine/docker/flymine/data/flymine/flymine
git checkout -- webapp/build.gradle
git pull
```

## The steps

### 1. Look

```bash
D=~/intermine/docker/flymine
cd $D
docker ps --format '{{.Names}}' | grep -i flymine
grep -n -E 'systemProp\.(imVersion|bioVersion)' data/flymine/flymine/gradle.properties
docker exec flymine_tomcat ls /usr/local/tomcat/webapps
```

You should see the Tomcat and nginx containers, the two version lines (`5.1.+`), and `flymine.war`.
If a path or name differs, use what you see in every later step.

### 2. Back up what changes

```bash
mkdir -p ~/backup-before-5.1.1
cp data/flymine/flymine/gradle.properties ~/backup-before-5.1.1/
cp data/flymine/flymine/webapp/build.gradle ~/backup-before-5.1.1/webapp-build.gradle
docker cp flymine_tomcat:/usr/local/tomcat/webapps/flymine.war ~/backup-before-5.1.1/
ls -l ~/backup-before-5.1.1
```

The saved WAR is the quickest way back.

### 3. Version

If the two lines say `5.1.+`, change nothing: the build in step 5 takes the newest 5.1.x on Maven Central.
If they name an exact version, change both to `5.1.1`.

### 4. Optional: switch off the DWR test pages

DWR (Direct Web Remoting) is the library the classic pages use to call the server from JavaScript. It has test pages at `/dwr/index.html`, switched on by a `debug` flag of the `dwr-invoker` servlet in InterMine's `WEB-INF/web.xml`.

The upgrade by itself does not change this flag: 5.1.1 and 5.0.9 still have `debug` at `true`, as every earlier release did.
Switching it off is recommended, not essential. With the fixes in place the test pages give no extra access, but a public mine has no use for them.

To include it, do this before `make shell` in step 5. Open `data/flymine/flymine/webapp/build.gradle` in an editor, paste these lines at the very end, and save:

```groovy
tasks.matching { it.name == 'addStrutsConfig' }.all {
    doLast {
        def webXml = file("$buildDir/explodedWebApp/WEB-INF/web.xml")
        def text = webXml.getText('UTF-8')
        def dwrDebug = '(<servlet-name>\\s*dwr-invoker\\s*</servlet-name>' +
            '(?:(?!</servlet>)[\\s\\S])*?' +
            '<param-name>\\s*debug\\s*</param-name>\\s*' +
            '<param-value>\\s*)(true|false)(\\s*</param-value>)'
        def m = (text =~ dwrDebug)
        if (!m.find()) {
            throw new GradleException("DWR debug setting not found in " + webXml)
        }
        webXml.write(m.replaceFirst('$1false$3'), 'UTF-8')
        println "DWR debug pages switched off in " + webXml
    }
}
```

No line is longer than 81 characters, so pasting into a terminal editor cannot break one.
Indentation does not matter. Start the block on a new line after the last `}` of the file.

What the lines do: the task `addStrutsConfig` unpacks InterMine's `web.xml` into the mine's build folder. Straight after it, these lines rewrite the one value from `true` to `false`.
If the setting is not found, the build stops with an error, so it cannot pass silently.

Notes:

- The lines were first run on Gradle 4.9 against the `web.xml` of InterMine 5.1.1, where they changed exactly one line. They then ran in both mines' builds on 9 December 2026 (5.1.1 and 5.0.9); both WARs had `debug` at `false`.
- If the build in step 5 fails because of these lines, remove them and build again. The security fixes do not depend on them.
- The file is part of the mine's own source. Until the pull requests named above are merged, the change is a local edit on the server: a fresh checkout would not have it.
- InterMine 5.2.0 and 6.0.0 have the flag at `false` already. Remove the lines when the mine moves to one of those.

### 5. Build the WAR and check it before deploying

```bash
make shell
cd ~/flymine/flymine
./gradlew clean --refresh-dependencies
./gradlew war --refresh-dependencies
unzip -l webapp/build/libs/*.war | grep -E 'intermine-(api|webapp|objectstore|pathquery)|bio-(core|webapp)'
```

`--refresh-dependencies` matters: Gradle caches the answer for a `+` version for 24 hours, and without the option it may build the old version again.

First WAR check: every line of the listing must show `5.1.1` and none `5.1.0`.
If the build fails or the listing shows 5.1.0, stop here: the live site is untouched. If it shows 5.1.0, write `5.1.1` exactly in step 3 and build again.

Second WAR check, only if you did step 4:

- `./gradlew war` printed `DWR debug pages switched off in ...`. If that line did not appear, the flag was not changed.
- This command prints a line containing `false`:

  ```bash
  unzip -p webapp/build/libs/*.war WEB-INF/web.xml | grep -A12 'dwr-invoker</servlet-name>' | grep -A1 '>debug<'
  ```

Stay in the builder shell for step 6. A new `make shell` is a new container, but the build output is in the mine source folder and is kept.

### 6. Deploy

Still inside the builder shell:

```bash
./gradlew cargoRedeployRemote
exit
```

### 7. Check the version

```bash
curl -s https://www.flymine.org/flymine/service/version/intermine
```

The answer must be `5.1.1`.

Then, in a browser: open BlueGenes, run a template, open a list, log in, open a report page, and open the classic home page at `https://www.flymine.org/query/begin.do`.

### 8. Check the DWR test pages

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://www.flymine.org/query/dwr/index.html
```

The answer is `501` if the DWR block of step 4 is in the build, and `200` without it.

### 9. Afterwards, as superuser

A superuser is an administrator account of the mine. Log in as one and:

- check the list of superusers (MyMine, Users);
- renew the API keys of the administrative accounts;
- check that the public lists and templates are still public.

## HumanMine

The same steps, with these differences:

- **Names:** `D=~/intermine/docker/humanmine`, container `humanmine_tomcat`, WAR `humanmine.war`, source in `data/humanmine/humanmine` (in the builder shell `cd ~/humanmine/humanmine`), backup folder `~/backup-before-5.0.9`.
- **Step 3:** the file has `5.0.+`: change nothing. An exact version becomes `5.0.9`.
- **Step 4:** the same lines, at the end of `data/humanmine/humanmine/webapp/build.gradle`.
- **Step 5:** every line must show `5.0.9` and none `5.0.8`.
- **Step 7:** `curl -s https://www.humanmine.org/humanmine/service/version/intermine` must say `5.0.9`.
- **Step 8:** `https://www.humanmine.org/query/dwr/index.html`.

## The temporary web server rules

Both mines ran temporary nginx rules from 19 November until the upgrade; they were removed by restoring `nginx/nginx.conf.before-stopgap` (which differed from the running file minus the rules only by two blank lines), testing the file, and rebuilding the nginx container.

The commands, from the mine folder on the host (shown for FlyMine; the container name `flymine_nginx` is what step 1 lists):

```bash
cd ~/intermine/docker/flymine
cp nginx/nginx.conf ~/backup-before-5.1.1/nginx.conf.with-stopgap

# test the file to be restored; it is a fragment, so wrap it in a small main file
docker cp nginx/nginx.conf.before-stopgap flymine_nginx:/tmp/nginx-new.conf
docker exec flymine_nginx sh -c 'printf "events {}\nhttp {\n  include /tmp/nginx-new.conf;\n}\n" > /tmp/test-main.conf && nginx -t -c /tmp/test-main.conf'

# restore it and rebuild the container
cp nginx/nginx.conf.before-stopgap nginx/nginx.conf
docker-compose build nginx && docker-compose up -d nginx && docker-compose exec nginx nginx -t
```

Why the wrapping: `nginx/nginx.conf` is included inside `http { }` of the container's main configuration. Testing it directly with `nginx -t -c <that file>` fails with "gzip directive is not allowed here", although the file is correct.

The rules were removed only after step 7 had shown the new version. This section is not needed for a later rebuild: the rules are gone.

## Results, 9 December 2026

| | FlyMine | HumanMine |
|---|---|---|
| Version before / after | 5.1.0 / 5.1.1 | 5.0.8 / 5.0.9 |
| Version pin in `gradle.properties` | `5.1.+`, not edited | `5.0.+`, not edited |
| DWR block added (step 4) | yes | yes |
| WAR listing (step 5) | all 5.1.1 | all 5.0.9 (checked after the deploy) |
| `debug` of `dwr-invoker` in the WAR | `false` | `false` |
| Deployed with | `cargoRedeployRemote` | `cargoRedeployRemote` |
| Version address (step 7) | `5.1.1` | `5.0.9` |
| Temporary nginx rules | removed | removed |
| DWR test page (step 8) | `501` | `501` |
| Backups on the server | `~/backup-before-5.1.1` | `~/backup-before-5.0.9` |
| Superuser checks (step 9) | still to do when this was written | still to do when this was written |

Each backup folder holds the old WAR, `gradle.properties`, `webapp-build.gradle` and `nginx.conf.with-stopgap`.

## Going back

Going back puts the unfixed code on line again, and the advisories are now public. Do it only for as long as it takes to repair the build.
Put the temporary nginx rules back first: copy the saved `nginx.conf.with-stopgap` to `nginx/nginx.conf`, test it wrapped as above, and rebuild the nginx container.

Then (shown for FlyMine):

```bash
D=~/intermine/docker/flymine
docker cp ~/backup-before-5.1.1/flymine.war flymine_tomcat:/usr/local/tomcat/webapps/flymine.war
cp ~/backup-before-5.1.1/gradle.properties $D/data/flymine/flymine/gradle.properties
cp ~/backup-before-5.1.1/webapp-build.gradle $D/data/flymine/flymine/webapp/build.gradle
```

Tomcat redeploys the WAR by itself. If it does not, restart the Tomcat container from the mine folder: `docker-compose restart tomcat`.
The version address must say `5.1.0` again (`5.0.8` for HumanMine).

Note that the saved `gradle.properties` has `5.1.+`. A later build from it takes 5.1.1 again, which is what you want once the build is repaired.

## Rebuilding either mine later

Steps 1, 2, 5, 6, 7 and 8 are a complete rebuild of the web application.
Keep `--refresh-dependencies` in step 5, so that a newer 5.1.x or 5.0.x release is picked up.
If a build cannot find one of the mine's own `bio-source-...` jars, that is unrelated to the InterMine version: those jars are built from the mine's own sources.
