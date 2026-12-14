# SMS & Push Notification Portal

> **Case study.** This is an internal tool, and its source code is private. This repo documents design and engineering decisions.

A small, secure web portal that lets office staff send bulk SMS through a carrier's enterprise SMS gateway and send push notifications to mobile-app customers. It's in daily production use.

**My role:** design, implementation, tests, deployment (VPS, nginx, TLS).

## At a glance

| | |
|---|---|
| Runtime | Node.js with **zero npm dependencies** and no build step |
| Frontend | Plain HTML/CSS/JS served by the same server |
| Tests | **40+ tests** (`node --test`): gateway client, phone normalization, SMS segment counter, HTTP server |
| Features | Recipients and CSV import, live GSM-7/Unicode segment counter, batch sending with progress, history with search/pagination/CSV export, templates, push-notification tab |
| Deployment | VPS behind nginx + Let's Encrypt, process-managed, bound to localhost only |

## Why zero dependencies

The portal holds carrier credentials and can send messages billed to the company. Keeping the dependency tree empty makes the supply-chain attack surface tiny and the audit easy. Everything it needs (HTTP routing, `.env` parsing, cookie sessions, CSV) is a few hundred readable lines.

## Security design

- Single-password login with **rate limiting per client IP**, aware of trusted proxies.
- Session cookies are `HttpOnly`, `SameSite`, and `Secure` in production, and **Origin checks** guard every state-changing request against CSRF.
- The server binds to `127.0.0.1`, and only nginx is exposed.
- The server refuses to start without required secrets, and a mock mode lets the full UI be tested without touching the real gateway.

## Gateway integration details

- Token login is cached in memory, and on a `401` the client logs in again and retries once.
- A send only counts as successful when the HTTP status is 2xx **and** the gateway `statusCode` is `0`. Error arrays are flattened into a readable reason in the log.
- The segment counter shows the real cost before sending: GSM-7 vs UCS-2 detection, extended characters counted as two, and concatenated segment sizes.
- Each message gets a unique client transaction id for delivery-report correlation.

## Stack

Node.js (built-in `http`, `node:test`) · vanilla JS · nginx · Let's Encrypt · PM2

---

Built by **Mohamed Amin (real3adi)**. More work at [real3adi.space](https://real3adi.space/work).
