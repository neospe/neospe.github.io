---
title: A service mesh without Kubernetes, from a Makefile
date: 2026-12-05
topic: Infrastructure
tile: l
draft: true
cover: routing.svg
description: WireGuard between all nodes, S3 replicated across zones, and routes that workers publish from their container labels. No orchestrator, no shared state.
---

[autoops](https://github.com/neospe/autoops) sets up a cluster of Debian hosts across data centres from a Makefile,
over SSH: an encrypted overlay network between all nodes, S3-compatible storage replicated across zones, and HTTPS
ingress that routes to services by their container labels. There's no orchestrator and no shared state to keep
consistent. This post is about how the pieces fit, and what you give up compared with Kubernetes or Nomad.

## Everything is a pyinfra module

Each step is a [pyinfra](https://pyinfra.com/) module, run from your own machine against an inventory file:

```bash
make FIRST_IP="203.0.113.10" nodes    # base system, firewall, Docker, overlay, S3 cluster
make DOCKERFILES_PATH="../dockerfiles" services
make services-up
```

The inventory is Python: hosts with their IP, SSH settings, hostname, zone, group (bastion, worker, ...) and the
services they run. `FIRST_IP` names the node the cluster is bootstrapped from; after setup it's a node like any other.

## An overlay that every node trusts

[wesher](https://github.com/costela/wesher) builds a WireGuard mesh: every node connects to every other node, joins
with a shared cluster key, and reaches the others by hostname over the overlay interface. Overlay IPs are derived
from the hostnames, so they stay stable across rebuilds.

That overlay is the security boundary. The firewall allows SSH, HTTP(S) and wesher's two ports from outside, and
everything on the overlay interface. Internal services (Redis, Garage's RPC and S3 API, the backends) bind to overlay
IPs only. It's a simple model: one trusted network, encrypted on the wire, and nothing internal on a public address.

![Four nodes in two data centres, connected by a WireGuard full mesh](overlay.svg "Every node runs wesher, Garage and Docker; bastions add Traefik, Redis and CrowdSec, workers traefik-kop and the services. The overlay connects every node with every other.")

## S3 everywhere

Every node runs [Garage](https://garagehq.deuxfleurs.fr/), bound to its overlay IP. With `replication_factor = 2`,
each object is stored twice, in different zones, so a data centre can go away without losing data. Services get a
bucket and a key, and reach the S3 API on the overlay.

## Routing from container labels

This is the part that replaces an orchestrator's service discovery. Services are containers built on the hosts from
your own Dockerfiles and started with Docker Compose. A service that should be reachable from outside carries
[Traefik](https://traefik.io/) labels, as it would on a single Docker host:

```yaml
whoami:
  build: ./whoami
  network_mode: host
  command: --port 8000
  labels:
    - traefik.enable=true
    - kop.merge-lbs=true
    - traefik.http.routers.whoami.rule=Host(`example.org`)
    - traefik.http.routers.whoami.tls.certresolver=le
    - traefik.http.services.whoami.loadbalancer.server.port=8000
    - traefik.http.services.whoami.loadbalancer.healthcheck.path=/
    - traefik.http.services.whoami.loadbalancer.healthcheck.interval=2s
```

Traefik doesn't run on the worker, though. It runs on the bastions, and reads its configuration from Redis. On each
worker, [traefik-kop](https://github.com/jittering/traefik-kop) watches the local Docker daemon, turns the labels into
routers and services, with the worker's **overlay IP** as the backend address, and writes them into the bastion's
Redis. With `kop.merge-lbs=true`, several workers running the same service are added to one load balancer instead of
replacing each other.

![Requests flow from the load balancer through Traefik on the bastions to the workers; traefik-kop on each worker publishes routes into every bastion's Redis](routing.svg "Requests go through a bastion's Traefik to a worker's overlay IP. Routes go the other way: traefik-kop on each worker writes them into the Redis of every bastion.")

So deploying a service to another worker means adding it to that worker's compose file. The worker publishes its own
route; nothing central has to be told.

## Several bastions, nothing to sync

Ingress needs more than one bastion, and the obvious way to share routes between them would be a replicated Redis.
autoops avoids that: a worker publishes to every bastion. If the inventory lists several bastions as the worker's
`traefik_host`, it runs one traefik-kop instance per bastion, `traefik-kop@<bastion>` as a systemd unit, each writing
to that bastion's Redis.

Every bastion therefore has the complete routing table, built independently, and any of them can take the traffic.
In front of them goes whatever distributes requests across data centres: a load balancer, a provider's floating IP,
or DNS with health checks.

One catch with several bastions: Let's Encrypt's HTTP challenge may reach a different bastion than the one that
ordered the certificate. The DNS challenge avoids it.

## How it behaves

On two 1-vCPU cloud VMs, one bastion served about 1,200–1,600 HTTPS requests per second to a minimal backend, the
overlay added well under a millisecond of latency, and losing a worker or restarting Traefik caused a few seconds of
errors at most: the time until Traefik's health check takes the backend out of rotation. Real services will be the
bottleneck long before the mesh is.

Deploys are rolling, one host at a time: `make SERVICE=whoami deploy` rebuilds the image on all hosts in parallel,
then replaces the container host by host, waiting until each new one runs and passes its health check. A service on
several hosts stays reachable throughout.

## What you give up

This is a deliberately small system, and the trade-offs are real:

- **No scheduler.** Which service runs where is written in the inventory. Nothing moves a service when a node dies;
  the other workers with the same service keep serving.
- **Host network mode.** Containers share the host's network: no isolation between containers on a host, and services
  on one host need distinct ports. It's what makes the overlay IPs usable as backends without another network layer.
- **One trusted network.** Every node can reach every service on every other node.
- **Manual removal.** Adding a node is a re-run; removing one means taking its storage out of Garage's layout and
  stopping wesher by hand.
- **No metrics or alerting.** Logs go to `/containers/log` on each host.

In return, every part is a single binary or a container you can inspect with the usual tools, the whole state of the
cluster is the inventory plus what runs on the hosts, and there is no control plane that can fail. autoops is designed
for up to 150–200 nodes; for a cluster of that size with a known set of services, that's often the better trade.
