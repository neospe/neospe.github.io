---
title: Squid as a credentials proxy for agent sandboxes
date: 2026-12-12
topic: Systems
tile: w
description: A coding agent in a sandbox needs access to a few services, but not to the tokens. Squid can add them outside the sandbox and limit which hosts and paths are reachable.
---

A coding agent runs commands, installs packages and reads text from the internet, so it's usually put into a sandbox: a
virtual machine, a container or a separate user. It still has to talk to a few services that need a token, such as a
model API or GitHub. If the token is in the sandbox, everything that runs there can read it and send it elsewhere.

The token can stay outside if a proxy adds it to the requests. There are several new tools for this. I use
[Squid](https://www.squid-cache.org/), which is in the package repositories of most systems, is actively maintained, and
has all the necessary parts: TLS interception, access rules and header rewriting.

![The sandbox sends requests without a token; Squid checks host and path, adds the token and forwards them](cover.svg "Requests leave the sandbox without a token. Squid checks the host and path, adds the token and opens its own TLS connection to the service.")

## Intercepting TLS

To add a header to an HTTPS request, the proxy has to see the request. Squid does this with a certificate authority of
its own: it creates a certificate for each host on the fly, and the programs in the sandbox trust that authority.

```sh
openssl req -x509 -new -newkey rsa:3072 -nodes -days 3650 -sha256 \
    -subj "/CN=egress proxy CA" \
    -addext "basicConstraints=critical,CA:true" \
    -addext "keyUsage=critical,keyCertSign,cRLSign" \
    -keyout ca.key -out egress-ca.crt
cat egress-ca.crt ca.key > /etc/squid/ssl/ca.pem
```

The key stays with Squid, readable only by root and Squid's group. The sandbox gets `egress-ca.crt`. Squid also needs a
directory for the generated certificates, which `security_file_certgen -c` creates.

## The configuration

This is the main file. `192.0.2.1` is the address at which the sandbox reaches the proxy, and `192.0.2.10` is the
sandbox. Paths differ between systems.

```squid
http_port 192.0.2.1:3128 ssl-bump tls-cert=/etc/squid/ssl/ca.pem generate-host-certificates=on dynamic_cert_mem_cache_size=4MB
sslcrtd_program /usr/local/libexec/squid/security_file_certgen -s /var/squid/ssl_db -M 4MB
tls_outgoing_options cafile=/etc/ssl/cert.pem

acl CONNECT method CONNECT
acl SSL_ports port 443
acl https proto HTTPS
acl step1 at_step SslBump1
acl clients src 192.0.2.10
acl bumped ssl::server_name none.invalid

http_access deny !clients
http_access deny CONNECT !SSL_ports

# one file per service
include /etc/squid/services/*.conf

# read the host name, intercept the listed services, refuse the rest
ssl_bump peek step1
ssl_bump bump bumped
ssl_bump terminate all

http_access deny all

# drop the client's credentials, then add the real ones
request_header_access Authorization deny all
request_header_access X-Api-Key deny all
include /etc/squid/secrets.conf

cache deny all
via off
forwarded_for delete
```

Only services with a file of their own are reachable. The `bumped` list starts with a name that doesn't exist, and each
service file adds its host to it.

`tls_outgoing_options` names the system's certificate authorities, with which Squid verifies the real server. The
sandbox can't do that itself anymore, because it only sees Squid's certificate.

## One file per service

A service file lists the host and the paths that are allowed. For a model API, that can be just two:

```squid
acl llm dstdomain api.example.com
acl bumped ssl::server_name api.example.com
acl llm_paths urlpath_regex ^/v1/messages$ ^/v1/models$
http_access allow CONNECT llm
http_access allow https llm llm_paths
```

For GitHub, the paths can separate reading from writing. `git fetch` and `git push` over HTTPS use different ones, so
this allows cloning and fetching, and a push gets a 403:

```squid
acl github dstdomain github.com
acl bumped ssl::server_name github.com
acl github_read urlpath_regex ^/[^/]+/[^/]+/info/refs\?service=git-upload-pack$ ^/[^/]+/[^/]+/git-upload-pack$
http_access allow CONNECT github
http_access allow https github github_read
```

The tokens are in `secrets.conf`, with the same permissions as the key:

```squid
request_header_add x-api-key "THE_REAL_KEY" https llm
request_header_add Authorization "Basic BASE64_OF_x-access-token:TOKEN" https github
```

The `https` condition is there so that a token is never added to an unencrypted request. After a change,
`squid -k reconfigure` loads the new files.

## In the sandbox

The programs need the proxy address and the certificate. `egress-bundle.pem` contains the system's certificate
authorities plus the one from above:

```sh
export HTTPS_PROXY=http://192.0.2.1:3128 https_proxy=http://192.0.2.1:3128
export SSL_CERT_FILE=/etc/ssl/egress-bundle.pem
export CURL_CA_BUNDLE=/etc/ssl/egress-bundle.pem
export GIT_SSL_CAINFO=/etc/ssl/egress-bundle.pem
export LLM_API_KEY=dummy
```

curl, git and programs written in Go work with this unchanged and use the normal URLs. Many clients want to see some API
key before they send anything, hence the dummy, which Squid removes.

The variables only tell programs where the proxy is. A firewall rule outside the agent's control should block all other
connections from the sandbox, including DNS, which isn't needed because Squid resolves the names. It's also worth looking
for local services that forward things, such as a mail server.

## Testing it

A service that returns the request headers is useful for a first test. With `httpbin.org` added temporarily, a request
with a made-up `Authorization` and `x-api-key` comes back with only the key from `secrets.conf`. The other cases:

| Request from the sandbox | Result |
|---|---|
| allowed host and path | forwarded, with the token added |
| allowed host, other path | 403 |
| other host | 403 |
| the same API over plain HTTP | 403 |
| `git fetch` | works |
| `git push` | 403 |
| direct connection without the proxy | blocked by the firewall |

Squid's access log shows every request with host and path (query strings are cut off by default), so it also serves as a
record of what the agent did on the network:

```
TCP_MISS/200 GET https://github.com/neospe/autofit2/info/refs?
TCP_DENIED/403 GET https://api.example.com/v1/files
TCP_DENIED/200 CONNECT example.org:443
```

The last line is a refused host. Squid accepts the `CONNECT` in order to deliver its error page, and nothing is
forwarded.

The agent can still use a token for everything the rules allow, so tokens with narrow permissions remain useful, for
example a read-only one for GitHub. To rotate a token, only `secrets.conf` has to change.
