<!-- translation-of: docs/jenkins-setup.md sha256:cd5e2ad89a1d -->
# Setting up Jenkins for IlCarro

> Russian original: [jenkins-setup.md](jenkins-setup.md)

A step-by-step guide: how to connect IlCarro to the Jenkins that already runs for Phonebook.
How the pipeline itself works — see [`commands.md`](../commands.md) *(in Russian)*, section “CI: Jenkins”.

## 0. What must already be in place

The same Jenkins as for Phonebook: the `jenkins-master` container (the Jenkins version is pinned
in `Dockerfile.jenkins` of the Phonebook repository), started from the Phonebook repository with
`docker compose -f docker-compose.jenkins.yml up -d --build`.
IlCarro does not need a separate Jenkins: a second container named `jenkins-master` with host
ports 8081/50000 would not start next to the first one.

The web interface is published on host port 8081 (`"8081:8080"`: inside the container Jenkins
still listens on 8080) — host port 8080 is taken by the QA Bookings practice environment from the course.

Check that:

- http://localhost:8081 opens and the `Phonebook_Docker_Tests` job is there;
- Jenkins has **2 executors** (Manage Jenkins → Nodes → Built-In Node → Configure → Number of executors):
  IlCarro and Phonebook builds can run at the same time;
- Docker inside Jenkins sees the host's Docker. Nothing needs to be run in the Script Console: the first
  build checks this — the log of the `Prepare` stage will contain the output of `docker compose version`.
  Docker Compose **2.24.4 or newer** is required (`docker-compose.jenkins-build.yml` uses the
  `!reset` and `!override` tags). The Jenkins image from Phonebook installs compose from Docker's official
  repository when the image is built — if the version is old, rebuild the image (the command above).

## 1. Plugins

The same ones the Phonebook Jenkinsfile uses, except the Telegram part (IlCarro does not need Credentials Binding for
`TG_BOT_TOKEN`/`TG_CHAT_ID`). Manage Jenkins → Plugins → Installed plugins — all of them must
be enabled:

| Plugin | Why |
|---|---|
| **Pipeline** (`workflow-aggregator`) | Declarative Pipeline: `pipeline { … }`, `catchError`, `unstable`, `withEnv` |
| **Git** (`git`) | Pipeline script from SCM: Jenkins clones the repository itself |
| **GitHub** (`github`) | The “GitHub hook trigger for GITScm polling” trigger and receiving the webhook at `/github-webhook/` |
| **Allure Jenkins Plugin** (`allure-jenkins-plugin`) | The `allure(...)` step: the report and the trend chart on the build page |

“Install suggested plugins” installs these on the first start of Jenkins, except Allure. Since Phonebook
is built with an Allure report, all of this is already installed.

**Allure Commandline:** Manage Jenkins → Tools → Allure Commandline installations — there must be
an installation (Phonebook already has one). The Jenkinsfile does not refer to it by name and uses the one available.

## 2. Create the job

1. Dashboard → **New Item** → a name, for example `IlCarro_Docker_Tests` → type **Pipeline** → OK.
   The name becomes part of the build's compose project name (`ilcarro-jenkins-ilcarro-docker-tests-<N>`, where `<N>` is the build
   number); there are no restrictions on it — the Jenkinsfile converts it to a valid form itself.
2. In the **Triggers** section, tick **GitHub hook trigger for GITScm polling**.
3. In the **Pipeline** section:
   - Definition: **Pipeline script from SCM**;
   - SCM: **Git**;
   - Repository URL: `https://github.com/warmanofmars-star/QA3553_IlCarro_Tests.git`;
   - Credentials: **- none -** — the repository is public;
   - Branch Specifier: `*/main`;
   - Script Path: `Jenkinsfile`;
   - Lightweight checkout — can stay enabled;
   - checkout settings — as in the table below.
4. **Save**.

Do not add the `BROWSER` and `TEST_MARKER` parameters by hand: Jenkins reads them from the Jenkinsfile
during the first build. Until then the button is labelled **Build Now**; afterwards, **Build with Parameters**.
Build retention (section 7) and “no concurrent builds” are declared in the Jenkinsfile too.

### Checkout settings

These are target settings: they are not in the repository and are set by hand in the job configuration
(Configure → Pipeline → SCM) after the change that documents them is merged. Until then the job uses
the Git plugin defaults: it fetches every branch and tag with the full history and keeps branches deleted
on GitHub, with their objects, in the workspace forever.

| Setting | Value | What it changes |
|---|---|---|
| Repository → Advanced → Refspec | `+refs/heads/main:refs/remotes/origin/main` | only `main` is fetched, not every branch (pull request and Dependabot branches included) |
| Additional Behaviours → Advanced clone behaviours | Shallow clone on, depth `1`; Fetch tags off; Honor refspec on initial clone on | only the last commit, without history and tags: the pipeline does not read them. Without Honor refspec the first clone would still fetch every branch |
| Additional Behaviours → Prune stale remote-tracking branches | added | branches deleted on GitHub are removed from the workspace on the next fetch |

Lightweight checkout is a separate thing: it fetches only `Jenkinsfile` to read the pipeline. The settings
above apply to the full checkout of the workspace the build runs in. The one-time cleanup of a workspace
that has already grown is in section 7.

## 3. First build

1. Click **Build Now**. The first build runs with the default parameters: `chrome`, all tests.
   The first time it takes longer than usual: the test image is built and the Selenium Grid images are downloaded.
2. Open the build → **Console Output** and check:
   - in the `Prepare` stage — the `Параметры сборки` (“Build parameters”) block (browser, marker, compose project name
     `ilcarro-jenkins-…`) and the line `Docker Compose version …` — the version is 2.24.4 or newer;
   - in the `Prepare images` stage — pulling the images of the hub and of the node of the selected browser
     (only the missing ones) and building the test image;
   - in each part — the line `Отбор: -m "not selenium" | браузер: chrome | …` (“Selection: … | browser: …”) and `-m "selenium"`;
   - after each part — `Параметры в контейнере подтверждены: SeleniumBrowser=chrome, MarkerFilter=…` (“Parameters confirmed in the container”);
   - at the end — the cleanup: `docker compose down -v --remove-orphans` removes the containers, network
     and volumes of **only** this build's project (`ilcarro-jenkins-…`). The test image stays on purpose — it is
     the layer cache for the next build; a separate step removes only its old untagged versions
     (by the `ilcarro.jenkins.image` label).
3. Build colour: blue/green — all tests passed; **yellow (UNSTABLE)** — there are failed tests
   (known bugs in the report are xfailed, they do not colour the build); **red (FAILURE)** — the build is broken,
   the reason is at the end of the log and in the build description. Details — section 6.
4. The build page has an **Allure Report** link. The **Environment** block shows `JenkinsBrowser`
   and `SeleniumBrowser` with the same value, `JenkinsMarker` (the `TEST_MARKER` parameter),
   `JenkinsBuild`, `MarkerFilter` (`not selenium; selenium` for a full run).
5. Check that no containers are left after the build: `docker ps -a --filter "name=ilcarro-jenkins"` —
   empty.
6. Now **Build with Parameters** → `BROWSER=firefox` → the report and the log must show `firefox`.
   This guards against repeating a Phonebook problem, where the browser choice was once silently ignored.

## 4. GitHub webhook

The ngrok tunnel is the same as for Phonebook (`ngrok http 8081`). If it is already running, a new one
is not needed: one address receives webhooks from both repositories, and Jenkins itself matches the job by
repository URL.

1. Copy the HTTPS address from the ngrok console, for example `https://example-name.ngrok-free.dev`.
2. GitHub → the IlCarro repository → **Settings → Webhooks → Add webhook**:
   - Payload URL: `https://example-name.ngrok-free.dev/github-webhook/` (the trailing slash is required);
   - Content type: `application/json`;
   - Secret: empty;
   - Which events: **Just the push event**;
   - Active: ✓ → **Add webhook**.
3. GitHub sends a test ping right away: in the list of webhooks, the new webhook must show a green tick
   (Recent Deliveries → response 200).
4. Check: after the next push to `main` (for example, merging a PR) the job gets a new build
   with the cause “Started by GitHub push”. Pushes to other branches reach Jenkins too, but do not start
   a build: the job watches only `main`.

Every ngrok account, including a free one, has a permanent dev domain on `ngrok-free.dev`:
`ngrok http` uses it on every start. So the Payload URL is set up once
and does not change when the tunnel is restarted.

## 5. If something goes wrong

| Symptom | Where to look |
|---|---|
| `yaml: unknown tag !reset` / `!override` | an old Docker Compose in the Jenkins image — rebuild the image (section 0) |
| `Cannot connect to the Docker daemon` | the Jenkins container was started without `/var/run/docker.sock` or not as root — the Jenkins compose file in Phonebook |
| `Параметр BROWSER=… не дошёл до контейнера` (“the BROWSER parameter did not reach the container”) | the build is red on purpose: the tests ran in the wrong browser — attach the build log when reporting the problem |
| `не отобрано ни одного теста` (“no tests selected”) | an error in the selection expression; with a marker set, an empty part is allowed |
| `не скачан образ сервиса …` (“service image not pulled”) / `не собран образ тестов …` (“test image not built”) | the network, the Docker registry (the Docker Hub rate limit included), the base image or the dependencies — the log of the `Prepare images` stage; no tests ran |
| `тесты не запускались или их результаты не забраны` (“the tests did not run or their results were not collected”) | the stack of the part (hub, nodes, test container) did not start — the log of that part's stage |
| `контейнер qa-framework прошлой части не удалён` (“the qa-framework container of the previous part was not removed”) | the cleanup before the part did not work — `docker ps -a --filter "name=ilcarro-jenkins"` |
| `ВНИМАНИЕ: в результатах найдены секреты` (“WARNING: secrets found in the results”) | the build is red and the report is not published on purpose: the scanner output above it in the log names the file and the field — remove the secret from the code |
| No Allure Report link | the Allure plugin or the Allure Commandline installation (section 1) |
| A push does not start a build | the webhook's Recent Deliveries in GitHub, whether the ngrok tunnel is alive, the trigger checkbox in the job |
| Containers are left after the build | `docker ps -a --filter "name=ilcarro-jenkins"`; the cleanup command — in `commands.md` *(in Russian)* |

## 6. Build statuses

Stages: `Prepare` → `Prepare images` → `API and Playwright` → `Selenium (Grid)` → `post`.
`Prepare images` pulls the images of the hub and of the node of the selected browser (only the missing ones)
and builds the test image; each command is retried with a pause (the number of attempts and the pause are
at the end of `Jenkinsfile`). The test parts pull and build nothing (`--no-build`, `--pull never`).

The status of each part depends on its exit code and on the number of result files of that part
(`*-result.json`, one per test). The code alone is not enough: code 1 comes both from pytest (failed tests)
and from `docker compose` (the stack did not start). Each part starts from a clean slate — the compose project
of this build is removed and the results folder of the part is created anew — so the results of one part
cannot get into the count of another.

| Status | Meaning | Typical causes |
|---|---|---|
| `SUCCESS` | all selected tests passed | — |
| `UNSTABLE` | tests ran, some failed: code 1 and at least one result | a bug in the application, a flaky test, a test that needs fixing — see the Allure report |
| `FAILURE` | the build is broken, the result says nothing about the application | an image not pulled or the test image not built after all attempts (no tests ran, both parts skipped); the stack of a part did not start — 0 results with any code; pytest selected no tests (code 5) with no marker set; any other exit code; the `BROWSER` parameter or the selection did not reach the container; secrets in the results; the Allure report could not be generated |
| `ABORTED` | the build was stopped | by hand, or by the `timeout` of the `options` block |

- A failure of one part does not cancel the other (`catchError`), except a failure of `Prepare images`:
  without images both parts would fail for the same reason.
- A `FAILURE` set by the pipeline carries a reason: the line `Причина FAILURE: …` (“FAILURE reason”) at the end
  of the log, and the same reason in the build description. If something else failed the build (an exception
  in a step), the reason is `не определена — смотри лог сборки` (“not determined — see the build log”).
- The Allure report is published only if there is at least one result file: an empty report would look
  like a run without tests. A failure of the report step does not stop `post` — the cleanup still runs.
- `UNSTABLE` is set in one place only — code 1 with results, so a yellow build always means failed tests.

## 7. Build retention and disk space

### Build rotation

Build history in `jobs/` of `jenkins_home` grows with every build. The `buildDiscarder(logRotator(...))`
line in the `options` block of [`Jenkinsfile`](../Jenkinsfile) limits it; the numbers are changed there
and only there.

- **Kept:** the last `numToKeepStr` builds with their logs and results; the artifacts — the Allure report
  among them — only for the last `artifactNumToKeepStr` of them.
- **Deleted:** older builds as a whole, and the artifacts of kept builds outside the artifact limit
  (the build itself and its log stay, the Allure report link no longer opens).
- **When:** Jenkins applies a new setting at the end of the first build after the change: that build
  deletes everything over the limit at once. Later builds delete one old build each.
- **Irreversible:** deleted builds come back only by restoring a backup of `jenkins_home`
  (the procedure is in the Jenkins documentation of the Phonebook repository), which also rolls back
  everything else in the volume.
- The setting is per job: `Phonebook_Docker_Tests` has its own `Jenkinsfile`.

### What does not stay in the workspace

After the Allure report, `post` deletes `allure-results` (with videos) and `allure-report` from the workspace:
the Allure plugin has already stored the report in the build directory, and the next build starts from
a clean folder anyway.

### One-time cleanup of the workspace

The checkout settings (section 2) limit what is fetched from now on, but do not shrink a `.git` that has
already grown. Once, after setting them:

1. Configure → Additional Behaviours → Add → **Wipe out repository & force clone**, Save.
   For a Pipeline job Jenkins marks this option as DEPRECATED — this is expected and does not affect
   the one-time cleanup.
2. Run one build: it deletes the workspace and clones it again with the new settings.
3. Remove **Wipe out repository & force clone** and Save again. Left on, it re-clones on every build.
4. Check the size (the workspace is in `jenkins_home`, inside the container):

```bash
docker exec jenkins-master du -sh /var/jenkins_home/workspace/IlCarro_Docker_Tests/.git
docker exec jenkins-master git -C /var/jenkins_home/workspace/IlCarro_Docker_Tests count-objects -vH
```

The path is for the job `IlCarro_Docker_Tests`; a job with another name has its own folder name. A shallow
clone has the file `.git/shallow`; in `count-objects` look at `size-pack`.

### “Before” measurements

Before these changes: the job's `jobs/` — 806 MB, almost all of it `allure-report.zip` of the builds (the rotation
kept builds but did not limit their reports); the workspace — 381 MB, of which `.git` — 228 MB (leftovers of the
deleted `gh-pages` branch), the rest mostly `allure-results` with videos and `allure-report` of the last build.
