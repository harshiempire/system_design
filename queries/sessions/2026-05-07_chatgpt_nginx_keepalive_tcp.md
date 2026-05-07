---
date: 2026-05-07
source: chatgpt
topics:
  - nginx
  - tcp
  - keep-alive
  - proxy
  - upstream
  - websockets
  - epoll
wiki_pages:
  - "[[cdn]]"
  - "[[network_communication_tax]]"
anchor: Found keepalive_timeout 65 live in /etc/nginx/nginx.conf on the actual EC2
---

## Prior model (what I thought before)
Connection: keep-alive header was set somewhere in Express code.
nginx config only controlled proxy/upstream behavior.

## Gaps exposed
- keepalive_timeout 65 in nginx.conf http{} block is what generates Connection: keep-alive to the client — confirmed in the actual live config → [[network_communication_tax#2. TCP Handshake (~1 RTT)]]
- There are TWO separate keep-alive pools, not one: → [[cdn#TLS Termination at the Edge]]
    1. Client (Postman/browser) ↔ nginx  — controlled by keepalive_timeout 65
    2. nginx ↔ Express (upstream)        — NOT enabled by default, needs `keepalive 32` in upstream block
- Current upstream config has NO connection pooling to Express — nginx may open/close backend connections per request
- proxy_set_header Connection "upgrade" in proxy_params is globally applied — semantically wrong for normal REST requests, should only apply to WebSocket upgrades
- nginx uses epoll — each worker sits in epoll_wait() watching thousands of sockets, which is why keepalive is memory-efficient → [[network_communication_tax#CDN = Caching the Handshake]]
- worker_processes auto + worker_connections 1024 = roughly (cores × 1024) simultaneous connections

## What made it click (the anchor)
Running `sudo cat /etc/nginx/nginx.conf` and seeing:
    keepalive_timeout   65;
exactly where ChatGPT predicted it would be.

## My mental model now (own words — write this yourself)


## Open threads
- Add `keepalive 32` to upstream blocks? Would pool nginx↔Express connections. Worth it?
- Fix proxy_set_header Connection "upgrade" — use the map pattern:
    ```sh
    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
    }
    ```
- What does epoll actually do vs. older select/poll? Why does it scale better?
- nginx↔Express upstream keepalive: at what traffic level does this matter?
