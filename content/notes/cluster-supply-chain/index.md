---
title: Who can put code on your servers? A supply chain for a small cluster
date: 2026-12-05
topic: Infrastructure
tile: s
draft: true
description: Pinned binaries with checksums, Docker without Docker's APT repository, images built from source. And where pinning stops.
---

Every package repository, registry and download URL that a server pulls from is a party that can put code on it.
Most setups collect them without noticing: an APT repository per vendor, Docker Hub for every image, a `curl | sh`
in a provisioning script. [autoops](https://github.com/neospe/autoops) tries to keep that list short and each entry
pinned. This is what that looks like in practice, including the places where it stops.

![Where the software on the hosts comes from](cover.svg "Cluster tools and Docker packages pass through the admin machine and are checked there; Debian packages and base images come straight from their sources.")

## The inventory of sources

| Software | Source | Pinned by |
|---|---|---|
| wesher, Garage, traefik-kop | release downloads | version in the Makefile, SHA-256 in `assets/SHA256SUMS` |
| Docker | `.deb` files from download.docker.com | version in `docker.py` |
| your services | built on the hosts from your Dockerfiles | your Dockerfiles |
| base system, CrowdSec | Debian | Debian |

Writing this table down is the first step, and probably the most useful one. It's the answer to "what do we have to
trust", and it's short.

## Binaries: downloaded once, checked every time

The three cluster tools are single binaries. `make assets` downloads them for both architectures on your machine,
not on the servers, and checks them against a checksum file in the repository:

```make
assets:
	for arch in x86_64:amd64 aarch64:arm64; do \
		...
		curl -fsSL --retry 5 -o assets/$$a/garage \
		  https://garagehq.deuxfleurs.fr/_releases/$(GARAGE_VERSION)/$$a-unknown-linux-musl/garage && \
		...
	done
	cd assets && $(SHA256) -c SHA256SUMS
```

A mismatch stops the build. The pyinfra modules then upload the binaries from `assets/` to the hosts, so the hosts
never talk to GitHub or a release server, and every host gets byte-identical files.

The honest caveat: for Garage, which publishes no checksums of its own, the hashes in `SHA256SUMS` were recorded on
the first download. That's trust on first use. It doesn't prove the first download was genuine; it proves every later
one is the same. An upgrade means changing the version, downloading, verifying the new binaries yourself and
committing the new hashes, so a changed file shows up as a diff in review.

## Docker without Docker's repository

The usual installation adds Docker's APT repository and key to every host, after which `apt upgrade` installs
whatever that repository serves. autoops instead reads the package listing on download.docker.com for the host's
Debian release and architecture, picks the pinned versions, downloads the `.deb` files once into a local cache and
uploads them:

```python
url = 'https://download.docker.com/linux/debian/dists/' + codename + '/pool/stable/' + ARCH + '/'
for filename in set(re.findall(r'href="([^"/]+\.deb)"', listing)):
    name, version, _ = filename.split('_')
    if name in packages and version.split(':')[-1].split('-')[0] == VERSIONS[name]:
        ...
```

The hosts end up with a fixed Docker version, no extra APT source, and no upgrade that arrives with the next
`apt upgrade`. Upgrading Docker is a deliberate version change in one file.

## Images built from Dockerfiles

Services aren't pulled as finished images. Each host builds its containers from the Dockerfiles in your repository,
so the image contents follow from files you can read and review. The base images in the `FROM` lines still come from a
registry; the examples use official images, and pointing `FROM` at your own registry or a mirror closes that gap
too.

## Downloads through a proxy

All downloads on the admin machine go through `curl`, which honours `ALL_PROXY`. That makes it easy to route them
through Tor, for example, so that release servers don't learn which infrastructure is being built:

```bash
ALL_PROXY=socks5h://127.0.0.1:9050 make assets
```

With checksums in the repository, it also doesn't matter which path the bytes took.

## Where it stops

- **Debian itself.** The base system and CrowdSec come from Debian's repositories, signed by Debian. That's a trust
  decision too, just a well-established one.
- **Docker packages** are pinned by version, not by hash. A compromised download server could serve a different file
  under the same version number; caching the files and adding them to the checksum list would close that.
- **Base images** come from a registry, as above.
- **Python on the admin machine.** pyinfra comes from PyPI, pinned to one version in `requirements.txt`; its own
  dependencies aren't pinned.

None of this makes a cluster secure on its own. It makes the question "what runs on our servers, and who decided
that" answerable from the repository, and that's where most of the rest of security starts.
