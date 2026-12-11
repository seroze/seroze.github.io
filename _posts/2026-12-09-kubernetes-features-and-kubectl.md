---
layout: post
title: "[Kubernetes] What Kubernetes Gives You, and Driving It with kubectl"
date: 2026-12-09 00:00:00 +0530
categories: devops
tags: [kubernetes, kubectl, cka, devops, containers]
author: "Seroze"
published: true
---

This post stays at the functional level: what Kubernetes gives you, and how you tell it
what to do with `kubectl`. It doesn't cover how any of the components work inside.

## Contents
{:.no_toc}

* TOC placeholder — replaced by kramdown
{:toc}

## What Kubernetes gives you {#features}

You hand Kubernetes containers and a description of how they should run. It handles the
rest:

| Feature | What it means for you |
|---|---|
| Desired state | You declare "3 replicas of `nginx:1.27`" and the cluster keeps working until that's true |
| Self-healing | Crashed containers are restarted, and Pods on a dead node are recreated elsewhere |
| Scheduling | Pods are placed on nodes that have enough CPU and memory free |
| Scaling | Change the replica count by hand, or let an autoscaler do it based on load |
| Rolling updates and rollbacks | New versions roll out a few Pods at a time, and one command undoes it |
| Service discovery and load balancing | A Service gives a stable name and IP in front of Pods that come and go |
| Ingress | HTTP routing from outside the cluster to Services, by host and path |
| Config and secrets | ConfigMaps and Secrets are injected as env vars or files, separate from the image |
| Storage | PersistentVolumes attach disks to Pods and survive Pod restarts |
| Batch work | Jobs run to completion, and CronJobs run on a schedule |
| Isolation and access control | Namespaces split the cluster, RBAC controls who can do what, and resource quotas cap usage |
| Extensibility | Custom resources (CRDs) and operators let you add your own kinds |

## Architecture {#architecture}

A cluster has two halves. The **control plane** makes the decisions and stores the
state. The **worker nodes** run your Pods.

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 760 470" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Kubernetes architecture: kubectl talks to the API server in the control plane, which works with etcd, the scheduler and controller managers; kubelets and kube-proxies on worker nodes talk to the API server and run Pods" style="width:100%; height:auto; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;">
<style>
  .k-box { fill: var(--surface); stroke: var(--text); stroke-width: 1.2; }
  .k-txt { fill: var(--text); font-size: 13px; text-anchor: middle; dominant-baseline: middle; }
  .k-small { fill: var(--muted); font-size: 11px; text-anchor: middle; dominant-baseline: middle; }
  .k-title { fill: var(--heading); font-size: 14px; font-weight: 600; }
  .k-flow { stroke: var(--link); stroke-width: 1.6; fill: none; stroke-dasharray: 6 5; animation: k-dash 1.2s linear infinite; }
  .k-watch { stroke: var(--muted); stroke-width: 1.3; fill: none; stroke-dasharray: 3 4; animation: k-dash 2s linear infinite; }
  @keyframes k-dash { to { stroke-dashoffset: -22; } }
  @media (prefers-reduced-motion: reduce) { .k-flow, .k-watch { animation: none; } }
</style>
<defs>
  <marker id="k-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--link)"/></marker>
  <marker id="k-arrow-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--muted)"/></marker>
</defs>
<!-- user -->
<rect x="15" y="85" width="115" height="50" rx="8" class="k-box"/>
<text x="72" y="104" class="k-txt">kubectl</text>
<text x="72" y="122" class="k-small">you</text>
<!-- control plane -->
<rect x="160" y="20" width="585" height="175" rx="12" fill="rgba(42,122,226,0.06)" stroke="var(--link)" stroke-width="1.5" stroke-dasharray="8 5"/>
<text x="175" y="42" class="k-title">Control plane</text>
<rect x="350" y="85" width="170" height="50" rx="8" fill="rgba(42,122,226,0.18)" stroke="var(--link)" stroke-width="1.6"/>
<text x="435" y="104" class="k-txt" font-weight="600">kube-apiserver</text>
<text x="435" y="122" class="k-small">front door for everything</text>
<rect x="180" y="58" width="135" height="44" rx="8" class="k-box"/>
<text x="247" y="73" class="k-txt">kube-scheduler</text>
<text x="247" y="90" class="k-small">picks a node</text>
<rect x="180" y="125" width="135" height="44" rx="8" class="k-box"/>
<text x="247" y="140" class="k-txt">controller-manager</text>
<text x="247" y="157" class="k-small">fixes drift</text>
<rect x="565" y="58" width="160" height="44" rx="8" fill="rgba(210,153,34,0.18)" stroke="#d29922" stroke-width="1.4"/>
<text x="645" y="73" class="k-txt">etcd</text>
<text x="645" y="90" class="k-small">cluster state (key-value)</text>
<rect x="565" y="125" width="160" height="44" rx="8" class="k-box"/>
<text x="645" y="140" class="k-txt">cloud-controller-mgr</text>
<text x="645" y="157" class="k-small">optional, talks to cloud</text>
<!-- control plane flows -->
<path d="M130,110 L348,110" class="k-flow" marker-end="url(#k-arrow)"/>
<path d="M315,80 L348,97" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<path d="M315,147 L348,123" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<path d="M522,97 L563,80" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<path d="M522,123 L563,147" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<!-- worker nodes -->
<rect x="160" y="265" width="280" height="190" rx="12" fill="rgba(46,160,67,0.05)" stroke="var(--muted)" stroke-width="1.4" stroke-dasharray="8 5"/>
<text x="175" y="287" class="k-title">Worker node 1</text>
<rect x="465" y="265" width="280" height="190" rx="12" fill="rgba(46,160,67,0.05)" stroke="var(--muted)" stroke-width="1.4" stroke-dasharray="8 5"/>
<text x="480" y="287" class="k-title">Worker node 2</text>
<!-- node 1 -->
<rect x="175" y="300" width="120" height="40" rx="8" class="k-box"/>
<text x="235" y="320" class="k-txt">kubelet</text>
<rect x="305" y="300" width="120" height="40" rx="8" class="k-box"/>
<text x="365" y="320" class="k-txt">kube-proxy</text>
<rect x="175" y="350" width="250" height="30" rx="6" class="k-box"/>
<text x="300" y="365" class="k-small">container runtime (containerd)</text>
<rect x="175" y="395" width="75" height="44" rx="8" fill="rgba(46,160,67,0.2)" stroke="#2ea043" stroke-width="1.4"/>
<text x="212" y="417" class="k-txt">Pod</text>
<rect x="263" y="395" width="75" height="44" rx="8" fill="rgba(46,160,67,0.2)" stroke="#2ea043" stroke-width="1.4"/>
<text x="300" y="417" class="k-txt">Pod</text>
<rect x="350" y="395" width="75" height="44" rx="8" fill="rgba(46,160,67,0.2)" stroke="#2ea043" stroke-width="1.4"/>
<text x="387" y="417" class="k-txt">Pod</text>
<!-- node 2 -->
<rect x="480" y="300" width="120" height="40" rx="8" class="k-box"/>
<text x="540" y="320" class="k-txt">kubelet</text>
<rect x="610" y="300" width="120" height="40" rx="8" class="k-box"/>
<text x="670" y="320" class="k-txt">kube-proxy</text>
<rect x="480" y="350" width="250" height="30" rx="6" class="k-box"/>
<text x="605" y="365" class="k-small">container runtime (containerd)</text>
<rect x="480" y="395" width="75" height="44" rx="8" fill="rgba(46,160,67,0.2)" stroke="#2ea043" stroke-width="1.4"/>
<text x="517" y="417" class="k-txt">Pod</text>
<rect x="568" y="395" width="75" height="44" rx="8" fill="rgba(46,160,67,0.2)" stroke="#2ea043" stroke-width="1.4"/>
<text x="605" y="417" class="k-txt">Pod</text>
<!-- node -> api-server -->
<path d="M235,298 L400,138" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<path d="M540,298 L470,138" class="k-flow" marker-end="url(#k-arrow)" marker-start="url(#k-arrow)"/>
<path d="M365,298 L425,138" class="k-watch" marker-end="url(#k-arrow-m)"/>
<path d="M670,298 L500,138" class="k-watch" marker-end="url(#k-arrow-m)"/>
<text x="290" y="225" class="k-small" text-anchor="end">kubelet: watch Pods,</text>
<text x="290" y="240" class="k-small" text-anchor="end">report status</text>
<text x="640" y="225" class="k-small" text-anchor="start">kube-proxy: watch</text>
<text x="640" y="240" class="k-small" text-anchor="start">Services</text>
</svg>
<figcaption style="text-align:center; font-size: 0.9em; color: var(--muted);">Every component talks only to the API server. Nothing else reads etcd directly.</figcaption>
</figure>

What each piece does for you:

**Control plane**

- **kube-apiserver**: the only entry point. `kubectl`, the other control plane
  components and every kubelet read and write cluster state through it.
- **etcd**: the key-value store that holds every object (Deployments, Pods, Services,
  Secrets and so on). Back it up and you've backed up the cluster.
- **kube-scheduler**: picks a node for each new Pod that doesn't have one yet.
- **kube-controller-manager**: runs the control loops that compare desired state with
  actual state and close the gap. For example, the ReplicaSet controller creates Pods
  until the count matches, and the Node controller notices dead nodes.
- **cloud-controller-manager** (optional): talks to the cloud provider for load balancers,
  routes and node lifecycle.

**Worker nodes**

- **kubelet**: the agent on every node. It gets the Pods assigned to its node, has the
  container runtime start them, and reports their status back.
- **kube-proxy**: programs the node's networking so a Service's IP reaches its Pods.
- **container runtime**: containerd or CRI-O, the thing that actually runs containers.
- **Pod**: the smallest unit you deploy. One or more containers that share a network
  namespace and volumes.

## ReplicaSet vs DaemonSet vs StatefulSet {#workload-controllers}

All three are controllers that keep Pods running, but they suit different kinds of
workloads:

| Controller | What it manages | Example |
|---|---|---|
| ReplicaSet | A set number of interchangeable Pods | Keep 3 copies of a stateless web server running |
| DaemonSet | One Pod on every eligible node (or on selected nodes) | Run a log collector or monitoring agent on each node |
| StatefulSet | Pods that need stable identities and persistent storage | Run a database cluster where each member needs its own stable name and disk |

### ReplicaSet: a fixed number of interchangeable Pods {#replicaset}

With `replicas: 3`, Kubernetes keeps three matching Pods running. If a Pod fails, the
ReplicaSet creates a replacement. The Pods are interchangeable, so a replacement may get a
different name, like `web-7d4b9c-x2k8p`.

In practice you usually create a **Deployment**, which manages a ReplicaSet for you and
adds rolling updates:

```bash
kubectl create deployment web --image=nginx --replicas=3
kubectl get deployments,replicasets,pods
```

### DaemonSet: one Pod per eligible node {#daemonset}

A DaemonSet runs one copy of its Pod on each node that matches its rules. When a suitable
node joins the cluster, Kubernetes starts a Pod there too. There's no replica count: the
number of Pods follows the number of eligible nodes.

A logging agent is the typical example, since it has to read the logs stored on every
node. On a one-node Minikube cluster a DaemonSet usually runs a single Pod.

### StatefulSet: stable identity and storage {#statefulset}

A StatefulSet gives its Pods predictable names such as `db-0`, `db-1` and `db-2`. Each
Pod can keep its own persistent volume, and Kubernetes creates and removes the Pods in
order.

That's useful when each member has its own role or data, as in a database cluster. A
StatefulSet provides stable identity and storage, but it doesn't set up database
replication or backups for you.

**Quick rule:** use a Deployment (which manages ReplicaSets) for ordinary stateless apps, a
DaemonSet for node-wide agents, and a StatefulSet for workloads that need stable Pod
identity or storage.

## kubectl: imperative vs declarative {#imperative-vs-declarative}

`kubectl` supports both styles of management:

- **Imperative**: you tell the cluster each step. "Create this Deployment." "Scale it to
  5." "Delete it." You pick the operation every time.
- **Declarative**: you write down the desired state in a file and hand it over. Kubernetes
  works out what has to change and moves the cluster toward that state.

There's also a middle ground, imperative object configuration, covered below.

## Imperative commands {#imperative}

An imperative command is a **verb** applied to a **resource type**:

```
kubectl <verb> <resource> <name> [flags]
```

Verbs are things like `run`, `create`, `expose`, `scale`, `set`, `label` and `delete`.
Resources are the API kinds, the same thing you put in `kind:` in a manifest:

| Resource | Short name | What it is |
|---|---|---|
| `pod` | `po` | One or more containers scheduled together |
| `deployment` | `deploy` | Manages ReplicaSets, rolling updates and rollbacks |
| `replicaset` | `rs` | Keeps N identical Pods running |
| `daemonset` | `ds` | One Pod on every (or every matching) node |
| `statefulset` | `sts` | Pods with stable names and their own storage |
| `job` / `cronjob` | `cj` for cronjob | Run to completion, once or on a schedule |
| `service` | `svc` | Stable IP and DNS name in front of a set of Pods |
| `ingress` | `ing` | HTTP routing from outside into Services |
| `configmap` / `secret` | `cm` for configmap | Config and credentials for Pods |
| `persistentvolumeclaim` | `pvc` | A request for storage |
| `namespace` | `ns` | A named partition of the cluster |
| `node` | `no` | A machine in the cluster |

`kubectl api-resources` lists every kind your cluster knows, with its short name and API
group.

You can filter that list by the operations a resource supports:

<pre class="highlight"><code>$ kubectl api-resources <span style="color: var(--accent-red); font-weight: 600;">--verbs=get,list</span> | grep controller
replicationcontrollers   rc   v1        true   ReplicationController
controllerrevisions           apps/v1   true   ControllerRevision
</code></pre>

Here, <span style="color: var(--accent-red); font-weight: 600;">verbs</span> means the API
operations Kubernetes allows on a resource, not the kubectl commands. `--verbs=get,list`
keeps only the resources that support both:

- **get** reads one specific object, as in `kubectl get pod my-pod`.
- **list** reads a collection of objects, as in `kubectl get pods`.

So the output above is every resource with "controller" in its name that you can read
both ways. `kubectl api-resources -o wide` adds a VERBS column showing everything each
resource supports, such as `create`, `delete`, `patch`, `update` and `watch`.

Some examples:

```bash
kubectl run nginx --image=nginx                                  # one Pod
kubectl create deployment web --image=nginx --replicas=3
kubectl expose deployment web --port=80 --type=NodePort          # creates a Service
kubectl scale deployment web --replicas=5
kubectl set image deployment/web nginx=nginx:1.27                # rolling update
kubectl label pod nginx env=prod
kubectl delete deployment web
```

These are quick, but the cluster ends up holding state that isn't written down anywhere.
They also aren't repeatable: run `kubectl create deployment web ...` a second time and you
get `AlreadyExists`.

### Imperative object configuration {#imperative-object-config}

This sits in between. It uses files, but you still pick the verb yourself:

```bash
kubectl create -f web.yaml     # errors if it already exists
kubectl replace -f web.yaml    # overwrites the whole object; errors if missing
kubectl delete -f web.yaml
```

`-f` means "take the object from this file" instead of building it from command-line
arguments. More on it [below](#the-f-flag).

## Declarative: describe the state, then apply {#declarative}

In the declarative style you write the desired state in a manifest:

```yaml
# web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
```

From then on you only ever `diff` and `apply`:

```bash
kubectl diff -f web.yaml          # preview what would change
kubectl apply -f web.yaml         # creates it the first time, patches it after that
# edit replicas: 3 -> 5 in the file, then:
kubectl apply -f web.yaml         # only the replicas field changes
kubectl apply -f ./manifests/     # a whole directory
kubectl apply -k ./overlays/prod  # Kustomize
```

`apply` is safe to run as often as you like. The file is the source of truth, so it can
live in git and be reviewed like code.

### Using both together (CKA tip) {#cka-tip}

For the CKA, use both. Typing YAML from scratch is slow, so generate it with an imperative
command, edit it, then apply it:

```bash
kubectl create deployment web --image=nginx --replicas=3 \
  --dry-run=client -o yaml > web.yaml
# edit web.yaml
kubectl apply -f web.yaml
```

`kubectl run`, `create deployment/service/configmap/secret/role` and `expose` all
accept `--dry-run=client -o yaml`. `--dry-run=client` means nothing is sent to the
cluster, and `-o yaml` prints the object that would have been created. It's the fastest way
to scaffold manifests in the exam.

### --dry-run: client vs server {#dry-run}

`--dry-run` lets you check a request without changing the cluster. It takes three
values:

| Value | Where it runs | What you get |
|---|---|---|
| `client` | Only in kubectl, on your machine | kubectl builds the object locally and never sends it. Works with no cluster at all |
| `server` | On the API server | The request goes through the server's full validation and admission checks, but the object isn't saved |
| `none` | On the API server | The default: the operation runs for real. Same as leaving `--dry-run` out |

```bash
# client: build the object locally and print it (scaffolding)
kubectl create deployment web --image=nginx --dry-run=client -o yaml

# server: ask the API server "would this be accepted?" without saving anything
kubectl apply -f web.yaml --dry-run=server
kubectl create deployment web --image=nginx --dry-run=server
```

Use `client` to generate YAML. Use `server` to validate a manifest before applying it for
real. It catches things the client can't see, like an object that already exists, a
missing namespace, a field the cluster's API version rejects, an admission policy that
blocks it, or RBAC refusing you. `server` needs a reachable cluster and permission to make
that request.

Don't confuse `--dry-run` with `-f`. They're unrelated: `-f` says where the object comes
from (a file, directory, URL or stdin), and `--dry-run` says whether the request
actually takes effect.

## The kubectl verbs {#verbs}

`kubectl --help` sorts its commands into these groups (the exact list varies a little
between versions):

| Group | Verbs |
|---|---|
| Create and change | `create`, `run`, `expose`, `set`, `apply`, `edit`, `patch`, `replace`, `delete`, `label`, `annotate` |
| Inspect | `get`, `describe`, `explain`, `logs`, `events`, `top`, `diff` |
| Rollouts and scaling | `rollout`, `scale`, `autoscale` |
| Debugging | `exec`, `attach`, `port-forward`, `proxy`, `cp`, `debug`, `wait` |
| Nodes and cluster | `cordon`, `uncordon`, `drain`, `taint`, `cluster-info`, `certificate` |
| Config and meta | `config`, `auth`, `api-resources`, `api-versions`, `version`, `kustomize`, `plugin`, `completion` |

Some verbs take subcommands:

- `set image`, `set env`, `set resources`
- `rollout status`, `rollout history`, `rollout undo`, `rollout restart`
- `create deployment`, `create service`, `create configmap`, `create secret`, `create role`
- `config use-context`, `config get-contexts`
- `auth can-i`

For the CKA, the ones you'll use most are `get`, `describe`, `logs`, `exec`,
`create … --dry-run=client -o yaml`, `apply`, `edit`, `scale`, `set image`, `rollout`,
`label`, `expose`, `drain`/`cordon`, and `auth can-i`.

### logs vs describe {#logs-vs-describe}

- `kubectl logs` prints what the container process wrote to stdout/stderr. If the
  container never started, there's nothing to read.
- `kubectl describe pod` shows the Pod's current state as Kubernetes sees it, along with
  its recent **Events**. It works even when the container never started.

Here's a Pod whose image doesn't exist:

```bash
$ kubectl logs etcd-test
Error from server (BadRequest): container "etcd-test" in pod "etcd-test" is waiting to start: trying and failing to pull image
```

`logs` only says the container is waiting. `describe` gives the reason:

```bash
$ kubectl describe pod etcd-test
...
    State:          Waiting
      Reason:       ImagePullBackOff
...
Events:
  Type     Reason     Age                  From     Message
  Warning  Failed     34s (x5 over 3m25s)  kubelet  Failed to pull image "registry.k8s.io/etcd": ... registry.k8s.io/etcd:latest: not found
  Warning  Failed     8s (x12 over 3m25s)  kubelet  Error: ImagePullBackOff
```

No image tag was given, so Kubernetes pulled `:latest`, and that tag doesn't exist. The fix
is to recreate the Pod with an image tag that does exist.

As a rule of thumb, use `describe` when a Pod won't start (Pending, ImagePullBackOff,
scheduling problems) and `logs` once the app is running or crashing (`CrashLoopBackOff`,
with `--previous` to see the last crashed container's output). Note that `describe` needs
the resource type: `kubectl describe etcd-test` fails, while `kubectl describe pod etcd-test`
works.

## The -f flag {#the-f-flag}

`-f` is short for `--filename`. It tells kubectl to read the object(s) from a manifest
instead of building them from command-line arguments. It accepts:

- a file: `-f web.yaml`
- a directory: `-f ./manifests/`, adding `-R` to recurse into subfolders
- a URL: `-f https://…/web.yaml`
- stdin: `-f -`, as in
  `kubectl create deployment … --dry-run=client -o yaml | kubectl apply -f -`
- several at once: `-f a.yaml -f b.yaml`

A single file can hold several objects separated by `---`.

Each verb uses the file differently:

| Command | What it does | Fails when |
|---|---|---|
| `create -f` | Sends the whole object to the API server and creates it | An object with that kind, name and namespace already exists |
| `replace -f` | Swaps the live object for the one in the file entirely, so any field left out of the file is dropped | The object doesn't exist |
| `delete -f` | Reads only the kind, name and namespace from the file and deletes the matching objects. The rest of the spec is ignored | The object doesn't exist (unless `--ignore-not-found`) |
| `apply -f` | The declarative one. Creates the object if it's missing, otherwise patches only what changed | Rarely: it handles both cases |

## Labels and selectors {#labels}

```bash
kubectl label pod nginx env=prod
```

This adds the key/value label `env=prod` to that Pod's `metadata.labels`. Labels it already
has, like `run=nginx`, stay as they are. A few details:

- Changing an existing key needs `--overwrite`, for example
  `kubectl label pod nginx env=dev --overwrite`.
- Removing a label uses a trailing dash: `kubectl label pod nginx env-`.

It doesn't touch selectors, because a Pod has no selectors. Labels and selectors are two
halves of the same mechanism:

- **Labels** are tags on an object. They're just data.
- **Selectors** are queries that other objects use to find objects by their labels. A
  Service with `selector: app=web` sends traffic to every Pod with that label. A
  ReplicaSet uses its selector to count how many Pods it owns.

You can also query by label yourself: `kubectl get pods -l env=prod`.

One gotcha: if you remove or change a label that a ReplicaSet's selector depends on (for
example `app=web` on a managed Pod), the ReplicaSet stops counting that Pod. It then
creates a new one to get back to 3, and the relabelled Pod keeps running on its own.
People sometimes do this on purpose to pull a misbehaving Pod out of service for
debugging.
