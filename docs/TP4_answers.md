# Lab 4 Report

**Course:** DevOps  
**University:** Amar El Telidj University

## Students

- ALLALI Mohammed Mehdi
- ELGUAIZI Mohamed
- GADOUAR Islam

[Github Repo](http://github.com/meehdo/DevOps-CTF/)

---

# Exercise 1

### kubectl get pods -A shows pods that you did not create. Choose three of them. For each one, say in one line what the cluster cannot do without it

**Answer:**

- `kube-apiserver`: Without it the cluster can’t accept `kubectl` commands or other Kubernetes API requests.

- `etcd`: Without it, Kubernetes can’t store or retrieve the cluster’s state and configuration.

- `kube-scheduler`: Without it newly created Pods that need placement won’t be assigned to a node.

![](screenshots/TP4/partA1.png)
![](screenshots/TP4/partA2.png)

---

# Exercise 2

### (a) In two sentences: how does a Service find its pods?

**Answer:**

A Service finds pods by matching its selector against their labels, and Kubernetes records matching pod addresses in EndpointSlices

### (b) Why does it find no pod now?

**Answer:**

because by changing the label the service will look for scoreboard-v2 while the pod's label is still scoreboard.

![](screenshots/TP4/partB1.png)
![](screenshots/TP4/partB2.png)
![](screenshots/TP4/partB3.png)
![](screenshots/TP4/partB4.png)
![](screenshots/TP4/partB5.png)

---

# Exercise 3

### (a) After the first change: READY and RESTARTS

**Answer:**

The new pod showed READY 0/1 and RESTARTS 0. The old pod stayed 1/1 and running, so it could continue serving traffic while the replacement was unready.

### (b) After the second change: RESTARTS after two minutes

**Answer:**

4 restarts after 2m14s

### (c) Explain both results. Which probe reads which endpoint?

**Answer:**

Originally , /healthz was used by the startup and liveness probes so the pod wasn't restarted while /readyz was used by the the readyness probe , because of the DB error it just showed that the pod wasn't ready.

After the change /readyz was also used for the liveness which is what caused the restarts

### (d) The database is down. Why does the second configuration make the incident worse?

**Answer:**

Since the issue isn't because of the pod then the restarts won't be able to solve
The second configuration then is stuck in a loop of futile restarts so its better to just keep it out traffic instead.

![](screenshots/TP4/partC1.png)
![](screenshots/TP4/partC2.png)

---

# Exercise 4

### (a) Why? Give the status of the new pod. Name the behaviour of the Deployment that kept the old pod running

**Answer:**

The new pod encountered `ErrImagePull` , but the old pod was still running
So the smoke test passed since the old pod was still running and serving traffic

The rolling update strategy kept the old pod running until the new pod was ready

### (b) rollout undo does not replace Git. What record does it leave?

**Answer:**

It leaves the deployment's revision history

### (c) What does `k8s/deployment.yaml` say now?

**Answer:**

It is unchanged

![](screenshots/TP4/partD1.png)
![](screenshots/TP4/partD2.png)

---

# Exercise 5

### (a) A colleague reads only the repository. Which of these four changes can they see?

**Answer:**

None of them are visible in the repo.

### (b) Name a tool that solves this problem. In one line: how does it solve it?

**Answer:**

**Argo CD:** it watches the Git repository and compares the committed configuration with the cluster and can sync the cluster back to match Git.

![](screenshots/TP4/partE1.png)
![](screenshots/TP4/partE2.png)
