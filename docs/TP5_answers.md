# Lab 5 Report

**Course:** DevOps  
**University:** Amar El Telidj University

## Students

- ALLALI Mohammed Mehdi
- ELGUAIZI Mohamed
- GADOUAR Islam

[Github Repo](http://github.com/meehdo/DevOps-CTF/)

---

> **Note about the install.** The `stable` manifest of Argo CD (v3.6.4) crashed in our kind cluster:
> every pod stopped at once with exit code 139 (segmentation fault). Version v3.6.3 works,
> so we installed a fixed version:
> `kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml`.
> This is the same lesson as in lab 3: pin the version of your tools.

---

# Exercise 1

![](screenshots/TP5/partA1.png)

### (a) In which direction does the connection go?

**Answer:**

From the cluster to GitHub. Argo CD runs inside the cluster and goes to GitHub to read the `deploy` branch (it "pulls").
GitHub never connects to our cluster. That is why the cluster does not need a public address.

### (b) A GitHub Actions job runs `kubectl apply` itself. Compare the credentials that each method needs.

**Answer:**

- **GitHub Actions (push):** GitHub needs a kubeconfig with the right to change the cluster. We must save it as a secret in GitHub.
  Also, the cluster API must be reachable from the internet.
- **Argo CD (pull):** Argo CD only needs to *read* the repository. Our repository is public, so it needs no password at all.
  The cluster credentials never leave the cluster.

### (c) Which method is the smaller target for an attacker?

**Answer:**

Argo CD (pull). There is no cluster password stored in GitHub, and no open door to the cluster from the internet.
With the push method, anyone who steals the GitHub secret can control the cluster.

---

# Exercise 2

![](screenshots/TP5/partB1.png)

### (a) How many replicas are there after 20 seconds?

**Answer:**

3 replicas. Just after the command we see `3/5` (Kubernetes starts 2 new pods), but after 20 seconds it is back to `3/3`:
the number written in Git (`replicas: 3`, from Part D of the first run).

### (b) Which setting causes this?

**Answer:**

`selfHeal: true` in `syncPolicy.automated` of `cluster/argocd-app.yaml`.
Argo CD sees that the cluster is different from Git, and it changes the cluster back to what Git says.

### (c) During an incident, an engineer repairs production by hand. What does this setting mean for this engineer?

**Answer:**

The fix made by hand with `kubectl` does not stay. After a few seconds Argo CD puts back what is in Git, so the fix disappears
(and the problem comes back).

### (d) What must the engineer do instead?

**Answer:**

Make the fix in Git: change the file, commit and push to the `deploy` branch. Then Argo CD applies it.
This way the fix stays, and everybody can see it in the history.

---

# Exercise 3

![](screenshots/TP5/partC1.png)
![](screenshots/TP5/partC2.png)
![](screenshots/TP5/partC3.png)

### (a) How many minutes of total failure does the objective (99.5 % over 30 days) allow?

**Answer:**

30 days = 30 × 24 × 60 = 43 200 minutes.  
We can fail 0.5 % of the time: 43 200 × 0.005 = **216 minutes** (3 hours 36 minutes).

### (b) Give the error ratio that you measured. Compare it with 0.2.

**Answer:**

38 / 200 = **0.19** (19 %). It is very close to 0.2.
It is not exactly 0.2 because each request fails by chance (20 % chance each time). With only 200 requests, a small difference is normal.
(The `/metrics` line shows only the pod that answered the `curl`: 15 errors out of 80 = 0.19 too.)

### (c) With this ratio, how many hours does it take to spend the budget of the whole month?

**Answer:**

The budget is 216 minutes of *total* failure. With 19 % of errors, we spend it 0.19 times as fast:
216 / 0.19 ≈ 1 137 minutes ≈ **19 hours**.
(With exactly 0.2 it would be 216 / 0.2 = 1 080 minutes = 18 hours.)
So the budget of a full month is gone in less than one day.

### (d) Write a Prometheus expression for an alert on this objective.

**Answer:**

Error ratio of `/scoreboard` over the last 5 minutes, alert when it is above 0.5 %:

```promql
sum(rate(scoreboard_http_requests_total{route="/scoreboard", status="5xx"}[5m]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[5m]))
> 0.005
```

A better version (less noise) uses a "burn rate": alert when we spend the budget 14.4 times too fast over 1 hour
(at this speed, 2 % of the monthly budget is gone in 1 hour):

```promql
sum(rate(scoreboard_http_requests_total{route="/scoreboard", status="5xx"}[1h]))
/
sum(rate(scoreboard_http_requests_total{route="/scoreboard"}[1h]))
> 14.4 * 0.005
```

---

# Exercise 4

### (a) What record does each one leave?

**Answer:**

- **`git revert`:** a new commit in Git (`Revert "deploy: inject 20% errors on /scoreboard"`), with the author, the date and the reason.
  Everybody can see it in `git log` and on GitHub.
- **`kubectl rollout undo`:** only a new revision inside the cluster (`rollout history`). Git does not change.
  Nobody who reads the repository knows that it happened, and the history is lost if the cluster is deleted.

### (b) One minute later, someone runs `kubectl apply -f k8s/` from the `main` branch. What happens?

**Answer:**

- **After `git revert`:** nothing bad. The fix is already in Git, so the files say the same good thing as the cluster.
  And if the files were different, Argo CD would put back what the `deploy` branch says (self-heal).
- **After `rollout undo`:** the fix only lived in the cluster. `kubectl apply` writes what the files say over it,
  so the undo is erased. If the bad change was in the files, the bad version comes back.

---

# Exercise 5

![](screenshots/TP5/partD1.png)

> In the first try the canary file was copied from `deployment.yaml`, which already had `replicas: 3`, so 3 canary pods started.
> We fixed it with one more commit (`deploy: canary runs 1 replica`): 3 normal pods and 1 canary, as the lab asks.

![](screenshots/TP5/partD1b.png)
![](screenshots/TP5/partD2.png)
![](screenshots/TP5/partD3.png)

### (a) How are the 20 answers distributed?

**Answer:**

**16 decay** and **4 static**.

### (b) What decided this ratio?

**Answer:**

The number of pods. The Service sends traffic to every pod with the label `app: scoreboard`, more or less at random.
There are 3 normal pods and 1 canary pod, so the canary gets about 1 request out of 4 (25 %, so about 5 out of 20).
We got 4 because 20 requests is a small number, so chance plays a role.

### (c) What change sends about 10 % of the traffic to the canary?

**Answer:**

Change the number of pods: 9 normal replicas and 1 canary replica. Then the canary gets 1 / 10 = 10 % of the traffic.
(Another way is a tool that splits traffic by weight, like an Ingress or a service mesh, but here we only have the Service.)

### (d) Why did you remove the canary with `git rm` and not with `kubectl delete`?

**Answer:**

Because Argo CD makes the cluster equal to Git. With `kubectl delete`, the canary is still in Git, so Argo CD creates it again a few seconds later.
With `git rm`, the canary is gone from Git, so Argo CD deletes it (`prune: true`). And the decision is written in the history.

### (e) Automated canary analysis: name the metric and the rule that it uses.

**Answer:**

- **Metric:** the error ratio (5xx / all requests) from `scoreboard_http_requests_total`, measured on the canary pods and on the normal pods.
  Latency (`scoreboard_http_request_duration_seconds`) can also be used.
- **Rule:** for a fixed time (for example 10 minutes), compare the canary with the normal version. If the canary has more errors
  (or more than the objective, 0.5 %), remove it (rollback). If not, give it more traffic step by step until it replaces the old version.
  Tools that do this: Argo Rollouts, Flagger.
