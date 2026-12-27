---
title: Running a Signal client over Tor on OpenBSD
date: 2026-12-22
topic: Systems
tile: l
description: Building the terminal client faro on OpenBSD, adding a proxy setting that covers all of its connections, and using pf to restrict it to Tor.
---

[faro](https://github.com/harababurel/faro) is a Signal client for the terminal, written in Rust. It links to an existing
account like Signal Desktop does. I run it on OpenBSD, with all of its connections going through Tor. For this I added a
proxy setting to the library that does the networking, and a pf rule blocks everything that doesn't use the proxy.

## Building on OpenBSD

faro stores its messages in SQLCipher, an encrypted SQLite, which uses OpenSSL 3 functions (`EVP_MAC`, `OSSL_PARAM`)
that LibreSSL doesn't have. OpenBSD packages OpenSSL 3.5 so that it can be installed next to LibreSSL, and the build only
has to be pointed there. Signal's own library uses BoringSSL, whose Rust bindings need libclang:

```sh
doas pkg_add rust cmake protobuf openssl%3.5 llvm%22

git clone -b tor-proxy https://github.com/neospe/faro && cd faro
export OPENSSL_LIB_DIR=/usr/local/lib/eopenssl35
export OPENSSL_INCLUDE_DIR=/usr/local/include/eopenssl35
export RUSTFLAGS="-C link-arg=-Wl,-rpath,/usr/local/lib/eopenssl35"
export LIBCLANG_PATH=/usr/local/llvm22/lib
cargo build --release --locked -p faro
```

If the build stops with errors about `EVP_MAC`, the two `OPENSSL_` variables didn't reach it, and it has picked up
LibreSSL's headers from the base system. Both have to be set.

## How faro connects

faro is built on [presage](https://github.com/whisperfish/presage) and
[libsignal-service-rs](https://github.com/whisperfish/libsignal-service-rs). Between them, there are three separate
networking stacks:

| Used for | Library | Proxy support before |
|---|---|---|
| receiving, groups, attachments, contact list | reqwest | possibly through `HTTPS_PROXY` |
| sending | tonic (gRPC) | none |
| finding contacts by phone number | libsignal-net | available, but the code always chose a direct connection |

With `HTTPS_PROXY` alone, sent messages would still go out directly, so all three need to know about the proxy.

`torsocks` is the usual answer for programs like this. It intercepts the C library's network calls, so it depends on
every library using them in the expected way, and libsignal-net comes with a DNS resolver of its own. A setting in
the client itself is more reliable.

## A proxy setting

I added one setting to libsignal-service-rs that all three use. It's set once, before the first connection, and after
that there is no code path back to a direct one. faro has an option for it:

```sh
faro --proxy http://127.0.0.1:8118      # or FARO_PROXY=...
```

The proxy speaks HTTP CONNECT, which Tor can do itself with one line in `torrc`:

```
HTTPTunnelPort 8118
```

reqwest has support for that built in, and libsignal-net has it too, once it's told to use it. For gRPC it took a small
connector that asks the proxy for a tunnel and hands the open stream to tonic. TLS runs inside the tunnel, from faro to
Signal's servers.

![The bytes of a tunnel: the CONNECT request with the host name, Tor's reply up to the blank line, then TLS](cover.svg "Opening the tunnel for a gRPC connection. After Tor's reply, the same TCP connection carries TLS between faro and Signal.")

The connector reads Tor's reply one byte at a time and stops at the blank line. Everything after it belongs to the TLS
connection and is left for tonic to read.

Every host name is passed to the proxy as it is, and Tor resolves it at the exit. The
proxy itself has to be given as an IP address, so that it doesn't need a lookup either; faro refuses to start with a
host name there.

presage's link previews and faro's update check use the setting as well.

## Restricting faro with pf

pf can match the user that owns a socket, so the system can enforce the use of the proxy. faro runs under
its own system account, which is also called `faro`, with these rules in `pf.conf`:

```
pass out quick proto tcp to 10.0.2.2 port 8118 user faro
block return out log quick proto { tcp udp } user faro
```

`10.0.2.2` is where Tor runs in my setup, the host of the virtual machine that faro is in. The `proto` in the second line
is required, because `user` only works for TCP and UDP. Other protocols need raw sockets, which an ordinary user can't
open.

If Tor runs on the same machine, look at `set skip on lo` in the default `pf.conf`. pf then ignores loopback, so faro can
also reach a local DNS resolver, and that one makes its queries under another user. The rules above won't see it.

Before starting faro, I tried the rules as its user:

```
$ doas -u faro ftp -V -o /dev/null https://check.torproject.org/api/ip
ftp: check.torproject.org: no address associated with name
$ doas -u faro env https_proxy=http://10.0.2.2:8118 ftp -V -o - https://check.torproject.org/api/ip
{"IsTor":true,"IP":"185.220.101.149"}
```

A blocked lookup shows up in the log, here from `host signal.org`:

```
$ doas tcpdump -n -e -ttt -i pflog0
Dec 16 20:36:47 rule 7/(match) block out on vio0: 10.0.2.15.19237 > 10.0.2.3.53: 43465+ A? signal.org.(28)
```

Any connection that doesn't use the proxy fails and is logged with its destination.

## Results

Connecting, reading the contact list, sending, receiving, changing a group setting and downloading an image all work
over Tor. I left the client running for a week with the rules in place, and there were no leaks: pf didn't log a single
packet from faro.

The device was linked before I added the proxy. Linking and finding contacts by phone number use the same setting; I
haven't tried these two over Tor yet.

Tor hides the IP address from Signal, and it hides from the local network that Signal is used at all. Signal still knows
which account is connecting, and that account belongs to a phone number. If the phone it's linked to connects directly,
Signal sees that address as well. The exit node sees a TLS connection to `chat.signal.org`.

The library change is submitted as
[libsignal-service-rs#517](https://github.com/whisperfish/libsignal-service-rs/pull/517) so that other
clients built on the library can offer the same option. The `tor-proxy` branch of my
[faro fork](https://github.com/neospe/faro/tree/tor-proxy) already includes it.
