---
title: S3 across data centres with Garage, set up over SSH
date: 2026-12-05
topic: Infrastructure
tile: s
draft: true
description: Every node a storage node, two copies in different zones, a layout staged in parallel and applied once. And why replication isn't a backup.
---

[Garage](https://garagehq.deuxfleurs.fr/) is an S3-compatible object store built for exactly the setup that big
object stores handle badly: a few machines in different places, connected over the internet. In
[autoops](https://github.com/neospe/autoops), every node of the cluster runs it, so every service has S3 next to it,
and the data survives the loss of a data centre. Setting it up from pyinfra brought up a few details worth writing
down.

![Objects replicated across three zones](cover.svg "With replication factor 2, each object is stored on two nodes in different zones, so any one zone can go away.")

## Two copies, in different zones

The whole storage policy is one line of `garage.toml`:

```toml
replication_factor = 2
```

Garage places the copies of each object in different *zones*, which in autoops are the data centres (each host's
`zone` in the inventory). With nodes in three zones, any one zone can go offline and every object is still readable.
Two zones work too, but then losing one leaves a single copy of everything until it's back.

Garage listens only on the node's WireGuard overlay address: the S3 API on port 3900, the RPC between nodes on 3901,
static website hosting on 3902. Nothing of it is reachable from the internet; the nodes authenticate each other with
a shared RPC secret, and the overlay encrypts the traffic between them.

## Joining in parallel, applying once

pyinfra prepares all hosts in parallel, which shaped the bootstrap. Each node:

1. installs the binary and the config, starts Garage and waits for its node ID;
2. waits for Garage on the first node (up to five minutes, since that node is being set up at the same moment) and
   connects to it;
3. *stages* itself in the cluster layout, with its zone and a capacity:

```bash
garage layout assign <node id> -z <zone> -c 1GB -t <hostname>
```

Staging is safe to do concurrently; applying isn't. So applying is a separate module that runs only on the first
node, after all others have staged themselves. It reads the staged version from `garage layout show` and applies
exactly that one. On the first run, it also creates the bucket and an access key, and prints the key once.

Adding nodes later is the same run: the new nodes stage themselves, the layout is applied, and Garage moves data to
them in the background.

## Capacity is a weight

The `-c 1GB` isn't a quota. Garage uses capacities only as relative weights when it spreads data across nodes, so
giving every node the same value means an even spread. That's right for identical machines. With different disks,
the smallest one fills first, and assigning capacities in proportion to the real disk sizes is the fix.

## Small things that bit

- **Replacing a running binary.** Copying a new `garage` over the running one fails ("text file busy"). Uploading
  it as `garage.new` and renaming it over the old path works, because a rename replaces the directory entry while the
  running process keeps the old file.
- **Raspberry Pis.** Garage can keep its metadata in LMDB (the default here) or SQLite. autoops uses SQLite on
  aarch64 hosts whose hostname contains `rpi`, so mixed clusters with small boards need no extra config.
- **Nodes behind NAT.** When a node and the first node are both marked as behind NAT, the module binds Garage to the
  node's LAN address, so the two talk directly instead of through the overlay.

## Replication isn't a backup

With two copies in two zones, it's tempting to think of the data as safe. It is safe from a dead disk, a dead node or
a dead data centre. It isn't safe from a deleted bucket, an overwritten object or a buggy service: those changes
replicate as faithfully as everything else. An offsite copy, synced with an S3 client to storage that the cluster's
keys can't delete, is still needed.

Removing a node is also still manual: take its storage out of the layout with `garage layout remove`, apply, wait
until the data has moved, then switch it off. Garage makes that safe; it just doesn't happen on its own.
