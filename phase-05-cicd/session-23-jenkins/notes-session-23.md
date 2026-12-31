# Session Notes — Session 23: Jenkins Fundamentals

| Phase | Session | Labs | Read time |
|---|---|---|---|
| 5 · CI/CD Pipelines | 23 of 28 (1 of 6 in Phase 5) | [0501](0501-jenkins-on-ec2.md) · [0502](0502-jenkinsfile-pipeline.md) · [0503](0503-harden-jenkins.md) · [CI/CD cheat sheet](cheatsheet-cicd.md) | 15 minutes |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎯 The Session in One Sentence

Jenkins is a self-hosted CI/CD server that runs **jobs** as numbered **builds** on **executors**, best defined as a
**Jenkinsfile** in Git, extended by **plugins**, fed secrets through **credentials**, and only safe when it's private, role-based,
and builds on **agents** instead of the controller.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🗓️ Today's Plan (3 hours)

| Time | What |
|---|---|
| 0:00–0:10 | Why CI servers exist: from lab 0103's Git hook to a shared, logged, automatic build |
| 0:10–1:05 | Lab [0501](0501-jenkins-on-ec2.md): Jenkins on EC2 behind an SSH tunnel, unlock, plugins, API token, freestyle job, the `*/master` Fix-it |
| 1:05–2:05 | Lab [0502](0502-jenkinsfile-pipeline.md): Jenkinsfile, test report, artifact, deploy with one `sudo` rule, credentials, Poll SCM, the `\|\| true` Fix-it |
| 2:05–2:55 | Lab [0503](0503-harden-jenkins.md): agent and executors, users and roles, security settings, the Script Console Fix-it |
| 2:55–3:00 | Stop the server (`jenkins-down.sh`); the [quiz](quiz-session-23.md) is homework |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧠 Key Concepts

### Jenkins building blocks

| Concept | What it means | Remember |
|---|---|---|
| **Controller** | The Jenkins server: UI, config, history, scheduling | Holds every secret: protect it |
| **Job / project** | A configured task: source, steps, triggers | Freestyle (clicked) or Pipeline (code) |
| **Build** | One numbered run with a console log and a result | SUCCESS, FAILURE, UNSTABLE, ABORTED |
| **Workspace** | Where a build checks out and runs | `…/workspace/<job>` on the node |
| **Executor** | A slot that runs one build | Built-in node: set to **0** |
| **Agent / node** | Another machine or user that runs builds | Connected over SSH; chosen by **label** |
| **Plugin** | Adds features (Git, Pipeline, JUnit, credentials, …) | Code with full access: install few, update often |
| **API token** | Revocable password for scripts and the REST API | `curl -u user:token …/api/json` |

![Jenkins on EC2](images/0501-jenkins-on-ec2.svg)

### Pipelines as code

| Concept | What it means | Remember |
|---|---|---|
| **Jenkinsfile** | The pipeline, in Git next to the app | Reviewed, versioned, rebuilt anywhere |
| **Declarative syntax** | `pipeline { agent … options … stages { stage { steps } } post { … } }` | `steps { }` is required in a stage |
| **`sh`** | Runs a shell command; non-zero exit **stops** the pipeline | Never `\|\| true` on tests or scanners |
| **`archiveArtifacts`** · **`junit`** | Keep files · read test reports | `junit` in `post { always { } }` |
| **`withCredentials`** | A credential as a masked variable for one block | Single quotes: the shell expands it, Groovy doesn't |
| **Poll SCM** · **webhook** | Jenkins asks GitHub · GitHub tells Jenkins | Webhooks need Jenkins to be reachable |
| **UNSTABLE** | Tests failed but the steps "passed" | Usually means a gate was bypassed |

![The ob-deals pipeline](images/0502-jenkins-pipeline.svg)

### Hardening

| Concept | What it means | Remember |
|---|---|---|
| **Private by design** | No public port; SSH tunnel, VPN or SSO proxy | Jenkins on `127.0.0.1` + no 8080 rule |
| **Role-based authorization** | Global roles + item roles by name pattern | Test as the user: 200 vs 403 |
| **`Overall/Administer`** | Full control, including the Script Console | Script Console = root on the controller |
| **Credential scope** | Global (jobs) vs System (Jenkins itself) | Agent keys: System |
| **Settings** | Sign-up off, plain-text markup, no inbound agent port, CSRF on | Plus plugin updates and backups |

![Hardened Jenkins](images/0503-harden-jenkins.svg)

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Commands From This Session

| Command | What it does |
|---|---|
| `~/codekerdos/labs/jenkins-up.sh` · `jenkins-down.sh` | Start the server + SSH rule + tunnel · stop it |
| `ssh -fN -L 8080:localhost:8080 …` | A local port forward: the tunnel |
| `jssh '<command>'` | Run a command on `ob-jenkins` |
| `curl -u "$JUSER:$JTOKEN" http://localhost:8080/job/<job>/lastBuild/api/json?tree=number,result` | Read a build through the API |
| `curl -X POST -u … …/job/<job>/build` | Start a build |
| `curl -X POST -u … -H 'Content-Type: application/xml' --data-binary @config.xml '…/createItem?name=<job>'` | Create a job from XML |
| `curl -X POST -u … -F "jenkinsfile=<Jenkinsfile" …/pipeline-model-converter/validate` | Lint a Jenkinsfile |
| `sudo -l -U <user>` · `visudo -cf <file>` | What may a user run as root · check a sudoers file |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Common Mistakes

| Mistake | What happens | Do this instead |
|---|---|---|
| Opening port 8080 to the internet | Scanners find it within hours | Tunnel, VPN or SSO proxy |
| Branch Specifier `*/master` on a `main` repository | `Couldn't find any revision to build` | `*/main` |
| `pytest \|\| true` | Broken code deploys; the build goes yellow, not red | Let the test step fail |
| Building on the controller | Builds can read `JENKINS_HOME` and every credential | 0 executors on the built-in node, agents with labels |
| `NOPASSWD: ALL` for the build user | Any dependency gets root | One exact command per rule |
| Giving everyone admin | Script Console for all | Read-only + item roles |

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏢 Production Corner

- Jenkins sits behind SSO and a reverse proxy with HTTPS; agents are ephemeral containers or VMs.
- Jenkins is configured with **JCasC** (YAML in Git), plugins are pinned, upgrades are tested on a copy.
- Multibranch pipelines build every branch and PR with the same Jenkinsfile; shared libraries avoid copy-paste.
- `JENKINS_HOME` is backed up daily, and the backup is protected like the server (it holds `master.key`).

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🤖 AI Insight: Explaining a Console Log

Jenkins console logs are long. An AI tool can summarise one in seconds, **if** nothing secret is in it.

**Try it** with the Fix-it build from lab 0501:

```bash
source ~/codekerdos/labs/jenkins.env
curl -s -u "$JUSER:$JTOKEN" http://localhost:8080/job/ob-deals-nightly/1/consoleText | tail -15 > /tmp/log.txt
cat /tmp/log.txt
```

```text
This is the end of a Jenkins build log. Explain in two sentences why the build failed and what setting to check.
```

**Prove it:** the right answer names the **branch specifier** (`*/master` vs `main`). Typical AI errors: blaming credentials or
network access. Check every claim against the log.

**Takeaway:** paste only what's needed (the last lines, not the whole log), and never a log that could contain tokens.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 💬 Interview Questions

1. What problems does a CI server solve that a pre-commit hook doesn't?
2. Explain controller, agent, executor and workspace in Jenkins.
3. Freestyle job or Jenkinsfile? Why?
4. Walk me through a declarative Jenkinsfile you've written.
5. How do you give a Jenkins job a secret without it appearing in the log?
6. Why shouldn't builds run on the Jenkins controller?
7. How would you secure a Jenkins server on AWS?
8. Poll SCM or webhooks: what's the difference, and when would you choose each?

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📚 Official Documentation

- [Jenkins user handbook](https://www.jenkins.io/doc/book/) · [Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Securing Jenkins](https://www.jenkins.io/doc/book/security/) · [Managing nodes](https://www.jenkins.io/doc/book/managing/nodes/)

━━━━━━━━━━━━━━━━━━━━━━━━━━

**Next session:** Session 24 — **DevSecOps with Jenkins**: gitleaks, SonarQube Cloud, Snyk and Trivy as pipeline gates, and a
hardened container image.
