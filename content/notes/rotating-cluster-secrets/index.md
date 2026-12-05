---
title: Rotating every secret in a small cluster
date: 2026-12-05
topic: Infrastructure
tile: s
draft: true
description: Four secrets, three ways to rotate them. Whether old and new can be valid at the same time decides how much downtime a rotation costs.
---

A cluster built with [autoops](https://github.com/neospe/autoops) has four shared secrets: the Redis password between
bastions and workers, the RPC secret of the Garage storage nodes, the S3 keys that services use, and the cluster key
of the WireGuard mesh. Rotating them is routine, or should be. What makes each one easy or hard comes down to a single
question: **can the old and the new secret be valid at the same time?**

![Rotation timelines for four secrets](cover.svg "Where old and new can overlap, rotation costs nothing. Where they can’t, the interruption ranges from a second to the rebuild of the overlay.")

## S3 keys: overlap, then retire

S3 keys are the easy case, because Garage allows any number of keys per bucket. Rotation is two steps with an overlap
in between:

```bash
make rotate KEY=s3 FIRST_IP=203.0.113.10
```

creates a key named after the date (`autoops-20261205`) with the same read, write and owner access to the bucket, and
prints it once. The services get the new key (in autoops as `<< GARAGE_KEY >>` and `<< GARAGE_SECRET >>` in their
compose files, then `make services services-up`). Only when they all use it is the old one deleted:

```bash
make rotate KEY=s3 FIRST_IP=203.0.113.10 RETIRE=<old key id>
```

No request ever fails, and if something still used the old key, deleting it is the moment you find out, not the
moment you lose data.

## Redis password: a second of downtime per bastion

The Redis password is shared by Redis and Traefik on each bastion and by traefik-kop on every worker, which writes the
routes into Redis. Redis has a single `requirepass`, so there's no overlap: every party has to switch together.

The trick is that switching costs less than it seems. Running `services` and `services-up` with a new `REDIS_PWD`
restarts Redis, Traefik and traefik-kop with it. The routes are stored in Redis and survive its restart, so Traefik
comes back with the complete routing table, and each bastion is without Traefik for about a second.

## Garage RPC secret: all at once

Garage nodes authenticate each other with a shared RPC secret, and nodes with different secrets can't talk. There's no
way to have two valid at once, so the change has to happen on all nodes in the same step:

```bash
make rotate KEY=garage-rpc
```

generates one new secret (the first host that runs the module writes it, mode 600, to
`assets/garage-rpc-secret`), replaces it in every node's `garage.toml`, restarts Garage and waits until
`garage status` answers. pyinfra runs the step on all hosts in parallel, so the window in which the nodes disagree
is the length of a restart.

The one rule: don't limit this run to a group of hosts. A partial rotation splits the storage cluster in two.

## WireGuard cluster key: rebuild

wesher's cluster key admits nodes to the mesh. autoops doesn't swap it on a running overlay; rotating it means
building the overlay again:

```bash
make rebuild-overlay FIRST_IP=203.0.113.10
```

stops wesher on all nodes and removes its state and the `wgoverlay` interface, then runs the normal setup: the first
node creates a new cluster with a new key, and the others join it. Because autoops derives overlay IPs from the
hostnames, every node gets its old address back, and nothing that points at overlay IPs (Traefik backends, Garage,
Redis bindings) needs to change.

It costs the most: everything on the overlay is cut off for about 40 seconds. It's also the way out when the overlay
gets into a bad state, which makes it worth running once deliberately, before you need it.

## The pattern

| Secret | Old and new valid together? | Rotation | Interruption |
|---|---|---|---|
| S3 key | yes | create, switch, retire | none |
| Redis password | no | restart with the new one | about 1 s per bastion |
| Garage RPC secret | no | all nodes in one step | a Garage restart |
| WireGuard cluster key | no | rebuild the overlay | about 40 s |

The overlap is what makes rotation painless, and where a system offers it, it's worth using even if a switch-over
would be quick. Where it doesn't, two things keep the cost down: state that survives a restart (the routes in Redis),
and addresses that don't depend on the secret (overlay IPs derived from hostnames). With both, even the rebuild of a
whole network is a 40-second event that leaves no configuration behind to fix.
