---
layout: post
title: "[Kubernetes] The Spotify Outage: Two Controllers, One Replica Count"
date: 2026-12-21 00:00:00 +0530
categories: devops
tags: [outage, kubernetes, argocd, autoscaling, incidents, devops]
author: "Seroze"
published: true
---

I read Lorin Hochstein's post
[Spotify Incident – Sep 29, 2026](https://surfingcomplexity.blog/2026/12/19/spotify-incident-sep-29-2026/)
on his blog *Surfing Complexity*. It analyses
[Spotify's own incident report](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt).
Full credit to him for the analysis; this is my short understanding of it.

<div style="background: #c62828; color: #ffffff; padding: 1em 1.2em; border-radius: 6px; margin: 1.5em 0;">
<strong>The moral of the story:</strong> if two systems can control the same resource (here, the
replica count), draw a clear boundary and make exactly one of them the sole owner.
</div>

## The two controllers

- The **autoscaler (HPA)** changes the number of Pods based on load.
- **Argo CD** keeps the live cluster matching the config stored in git.

Say git asks for 3 Pods and the autoscaler has scaled up to 10. To Argo CD that looks like
drift, so it wants to go back to 3. The usual answer is to tell Argo CD to ignore the
replica count and leave it to the autoscaler.

## What broke

Spotify made two changes that were tested separately but conflicted when combined:

1. Some services moved from a Kubernetes `Deployment` to an Argo `Rollout`, a custom
   resource that supports canary and blue-green releases.
2. The list of fields excluded from the config diff was changed.

After that, every sync set the replica count back to its minimum. Hochstein's guess is that
the ignore rule didn't cover `Rollout` objects. Spotify hasn't published the exact config,
so that part is speculation.

One of the affected services handled login. With too few instances it was overloaded and
crashed, and the backlog of users needing new access tokens pushed traffic to 200 times the
pre-incident level at the start of recovery. The autoscaler couldn't win, because Argo CD
kept undoing its work.

## Who is killing my Pods?

What I found interesting is that Argo CD never shows up as the killer. It only edits a number:

```text
Argo CD                 lowers the replica count   <- the real cause
Rollout controller      shrinks the ReplicaSet
ReplicaSet controller   deletes the Pod            <- what you see first
kubelet                 stops the containers
```

So you walk up the chain, asking "who changed this?" at each step:

```bash
kubectl describe pod <pod>                             # crashing, or being deleted?
kubectl get events --sort-by=.lastTimestamp            # who deleted it?
kubectl get rollout <name> -o yaml --show-managed-fields   # who last set replicas?
```

If the API server's audit logs are enabled, they give the full history of who changed what.

## What I would have done

My first instinct was to disable the autoscaler, raise the replica count to the maximum in
git, and push. Over-provisioning first and investigating later is reasonable, but I had the
wrong suspect: the autoscaler was the one trying to help. A better order is:

1. **Pause Argo CD's auto-sync** for that app, so nothing reverts the fix.
2. **Scale up generously**, raising the autoscaler's minimum so it can't scale back down.
   Check that the cluster has room for the extra Pods.
3. **List every recent change**, including deployment tooling and shared config, not only
   the service's own code.

The lasting fix is to give the number one owner. Keep the *limits* (minimum and maximum) in
git, leave `replicas` out of it, and let the autoscaler pick the current value.

It's easy to say this in hindsight. Each change looked fine alone, and Spotify says it was
hard to tell whether crashes were causing the capacity loss or the other way round. One clue
I'll remember: **if a manual fix keeps reverting, some controller is undoing it.**
