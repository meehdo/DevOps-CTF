# Lab 6 Report

**Course:** DevOps  
**University:** Amar El Telidj University

## Students

- ALLALI Mohammed Mehdi
- ELGUAIZI Mohamed
- GADOUAR Islam

[Github Repo](http://github.com/meehdo/DevOps-CTF/)

---

# Exercise 1

### (a) Give the three numbers in order.

**Answer:**

125, 126, and 7.

### (b) Compare a dependency manifest against an SBOM, and explain the difference between Python packages and operating-system packages.

**Answer:**

A manifest lists direct dependencies only; an SBOM also lists transitive ones and everything in the image. Python packages are libraries, OS packages are system packages (`apt`/`dpkg`).

### (c) Which kind of package does pip-audit see?

**Answer:**

Python packages only.

---

# Exercise 2

### (a) Compare your current scan results against the baseline (2 findings in zlib1g).

**Answer:**

Baseline: 2 findings in `zlib1g`. Now (`grype sbom:./sbom.spdx.json --only-fixed`): 0 Critical and 31 High rows (11 distinct CVEs), all in `openssl`/`libssl3t64` and `libc`. That is more than the baseline, and `zlib1g` no longer appears.

```
grype sbom:./sbom.spdx.json --only-fixed
 ✔ Scanned for vulnerabilities     [84 vulnerability matches]
   ├── by severity: 0 critical, 89 high, 95 medium, 18 low, 55 negligible
   └── by status:   84 fixed, 173 not-fixed, 173 ignored
```

![](screenshots/TP6/partB_grype.jpg)

### (b) Why can different vulnerability scanners disagree on the same artifact or image?

**Answer:**

They use different vulnerability databases, package detection, and severity handling.

### (c) Why keep `sbom.spdx.json` even after the build finishes?

**Answer:**

It lists exactly what is in the image, so it can be rechecked against new advisories without rebuilding.

---

# Exercise 3

### (a) Read the successful output. List what the attestation proves about the image (repository, workflow, commit, ...).

**Answer:**

Verification passed (`exit=0`). It proves:

- **Repository:** `meehdo/DevOps-CTF`
- **Workflow:** `.github/workflows/ci.yml@refs/heads/main`
- **Commit:** `eecdfcd959939f9888ba1246364bc009b3b704c0`
- **Image digest:** `sha256:94cdc4390fc987f1e56524ae0b54a7d21275b32cf78b15a1445bf9ca46511ec8`

![](screenshots/TP6/partC_docker.png)

![](screenshots/TP6/partC_attestation.png)

### (b) Name the one thing that it does not prove.

**Answer:**

That the image has no vulnerabilities or malicious code.

### (c) Nobody had to store a signing key anywhere. Why? Use the permission `id-token: write` in your answer.

**Answer:**

`id-token: write` gives the job a short-lived OIDC token to sign with, so no key is stored.

![](screenshots/TP6/partC_ci.png)

---

# Exercise 4

### (a) What does a digest add? Answer with this question: who can change what the image name points to?

**Answer:**

A digest pins the exact image content and can't change without changing the image. Only someone who edits `k8s/deployment.yaml` on the deploy branch can change what is deployed.

![](screenshots/TP6/partD_deployment.png)

### (b) The manifest now contains only a hash. How do you keep it readable for a person?

**Answer:**

Add a comment with the commit SHA or version next to `image:`, and write clear commit messages.

---

# Exercise 5

### (a) Four DORA numbers, commands/observations, and assumptions

**Answer:**

| Metric | Value | Assumption |
| :--- | :--- | :--- |
| Deployment frequency | 9 `deploy:` commits (4 on 12-07, 4 on 12-08, 1 on 12-12) | Each `deploy:` commit is one deployment |
| Lead time for changes | About 1-2 minutes between commits in a session | Commit times show when changes shipped |
| Change failure rate | 0 failed CI runs out of 12; 2 reverts of the 20% error injection | Reverts and CI status approximate failures (the injections were deliberate) |
| Time to restore | 1m 41s (12-07) and 1m 25s (12-08) | Commit times match outage start and recovery |

Commands used:

```
git log origin/deploy --grep='^deploy:' --format='%ad' --date=short | sort | uniq -c
git log origin/deploy --format='%ad %s' --date=iso | grep -E 'deploy:|Revert'
gh run list --workflow=ci.yml --branch=main --limit 50 --json conclusion --jq '.[].conclusion' | sort | uniq -c
```

![](screenshots/TP6/partE_measure.png)

### (b) What cannot be measured honestly from this history, and what to record instead

**Answer:**
Lead time for changes and time to restore.
The deploy branch history only has the deploy commit time, not when the change was first committed or merged, nor when it was running in the cluster.
The commit/merge timestamp AND the Argo CD sync timestamp for each change, real incident start and recovery time should be recorded.

### (c) Two ways a team can deploy more often and make software worse

**Answer:**

- **Skipping checks:** deploying without tests, scans, or review lets bugs and vulnerabilities through.
- **No progressive delivery or rollback:** without canaries, probes, or error-budget gates, bad changes reach everyone and cause repeated outages.
