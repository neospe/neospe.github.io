---
title: SimpleX Chat on OpenBSD
date: 2026-12-16
topic: Systems
tile: s
description: Building the SimpleX terminal client on OpenBSD -current with GHC 9.10. The port consists of two small patches and a cabal.project.local.
---

[SimpleX Chat](https://simplex.chat/) is a messenger without user identifiers, and its terminal client is a single
Haskell program. There are no OpenBSD binaries, so I maintain a small port. The current version is based on
upstream's `stable` branch (7.1.9) and builds on OpenBSD -current. It consists of two patches of a few lines each and a
`cabal.project.local` that makes the dependencies build with the GHC in OpenBSD's packages.

![What had to change at each layer of the build](cover.svg "From the login class up to the application: what the build needs at each layer.")

## Memory limit

GHC needs more memory than OpenBSD's default login class allows. The limit belongs to the class, so the user has to be
in one that permits more:

```sh
doas pkg_add ghc cabal-install gmake gmp libffi libiconv
doas usermod -L staff youruser      # -L is the login class; -G would only add a group
doas vi /etc/login.conf             # staff: datasize-cur=infinity
doas cap_mkdb /etc/login.conf
```

Log in again and check with `ulimit -d`.

## Version bounds

Upstream builds with GHC 9.6 and freezes the Hackage index at 12 December 2023, which makes their builds reproducible.
OpenBSD -current has GHC 9.10.3. Each GHC release comes with its own version of `base` and the other boot libraries, and
the versions in the 2023 index don't accept the ones in 9.10.

A blanket `--allow-newer` gets past that, but it also lets the solver pick new versions of the TLS and HTTP libraries,
which SimpleX isn't tested with. It's enough to lift the upper bounds on the boot libraries. This goes into
`cabal.project.local`, next to the unmodified project file:

```
index-state: HEAD
allow-newer: *:base, *:ghc-prim, *:template-haskell, *:containers, *:bytestring,
             *:text, *:time, *:deepseq, *:filepath, *:directory, *:process,
             *:Cabal, *:ghc-bignum, *:binary, *:mtl, *:transformers, *:stm,
             *:unix, *:exceptions, *:array, *:constraints
```

Everything else still follows SimpleX's own bounds: `tls` stays at 1.9.0, `http2` at 4.2.2, `crypton` at 0.34.

The last entry, `constraints`, isn't a boot library. Version 0.13 exports something called `forall`, which GHC 9.10
treats as a keyword. SimpleX caps the package below 0.14 but only uses `Dict` from it, and that is the same in 0.14.

`cabal build --dry-run` shows whether the solver finds a plan, so most of the bounds can be sorted out before anything
compiles.

## TCP keepalive

SimpleX sets TCP keepalive per socket: the first probe after 30 idle seconds, then every 15, giving up after four.
Linux and macOS have socket options for that. OpenBSD only has `SO_KEEPALIVE` to turn it on. The timing is a
system-wide setting, and `netinet/tcp.h` doesn't define the `TCP_KEEP*` constants, so the file doesn't compile.

The patch leaves these calls out on OpenBSD:

```haskell
setSocketKeepAlive sock KeepAliveOpts {keepCnt, keepIdle, keepIntvl} = do
  setSocketOption sock KeepAlive 1
#if !defined(openbsd_HOST_OS)
  setSocketOption sock (SockOpt _SOL_TCP _TCP_KEEPIDLE) keepIdle
  setSocketOption sock (SockOpt _SOL_TCP _TCP_KEEPINTVL) keepIntvl
  setSocketOption sock (SockOpt _SOL_TCP _TCP_KEEPCNT) keepCnt
#endif
```

The system-wide timing then applies. By default, the first probe is sent after two hours:

```
$ sysctl net.inet.tcp | grep keepi
net.inet.tcp.keepinittime=75
net.inet.tcp.keepidle=7200
net.inet.tcp.keepintvl=75
```

SimpleX also pings its servers itself, every ten minutes by default, so a dead connection is noticed before that. If you
want it sooner, lower `net.inet.tcp.keepidle`; it then applies to every program that turns keepalive on.

## A duplicate field name

The second patch is for the newer compiler. One module exports both `GroupLinkInfo(..)` and `StoreError(..)`, and
both types have a field called `groupId`. GHC 9.10 rejects that as a duplicate export. Renaming the field in
`GroupLinkInfo` to `glGroupId` fixes it, in four lines.

## Building it

Both patches are single commits on top of upstream, in forks of
[simplexmq](https://github.com/neospe/simplexmq/tree/openbsd) (the protocol library) and
[simplex-chat](https://github.com/neospe/simplex-chat/tree/openbsd):

```sh
git clone -b openbsd https://github.com/neospe/simplex-chat
cd simplex-chat
sed -i -e 's|simplex-chat/simplexmq.git|neospe/simplexmq.git|' \
       -e 's|30d3edf0e272c2da0af64f83dce9b7d53a5f1eb2|03c9fe1b18287b09488665e21ec9f6057566b4de|' cabal.project
# create cabal.project.local as above
cabal update
cabal build -j exe:simplex-chat
cp $(cabal list-bin exe:simplex-chat) ~/bin/
```

The `sed` line points the pinned dependency at the patched commit. I keep the current version of these steps in a
[gist](https://gist.github.com/neospe/dc18d9453b5569d3090b117b3c52e149), and checked them from a fresh clone.

The result is a 136 MB binary. To run it on another OpenBSD machine, install `gmp`, `libffi` and `libiconv` there. It
reports itself as 7.1.6, because the version number in upstream's cabal file is behind the release.

I tested it by creating a profile and a contact address, then a channel with a phone as the second member. Messages
arrived through SimpleX's public relays. For use over Tor, the client has it built in:

```sh
simplex-chat --socks-proxy=127.0.0.1:9050 --host-mode onion --required-host-mode
```

With the last two options it only connects to servers that have an onion address.

Both patches are submitted upstream ([simplexmq#1789](https://github.com/simplex-chat/simplexmq/pull/1789),
[simplex-chat#7023](https://github.com/simplex-chat/simplex-chat/pull/7023)).
