# KeepUp Wiki

**KeepUp** is a single-binary, self-hosted uptime monitoring engine and public status page platform built in Rust (`tokio`, `axum`, and embedded SQLite in `WAL` mode).

## Architecture Overview

```text
+-------------------------------------------------------------------+
|                        KeepUp Single Binary                       |
|                                                                   |
|  +-----------------------+    +--------------------------------+  |
|  |   Tokio Async Engine  |    |        Axum HTTP Server        |  |
|  |  - HTTP/HTTPS Probes  |    |  - Admin Dashboard (/ & /app)  |  |
|  |  - TCP / DNS / ICMP   |    |  - Status Pages (/status/:slug)|  |
|  |  - SSL/Domain Expiry  |    |  - SVG Badges (/api/badge/:id) |  |
|  +-----------+-----------+    +---------------+----------------+  |
|              |                                |                   |
|              +---------------+----------------+                   |
|                              v                                    |
|                 +-------------------------+                       |
|                 |   SQLite (WAL Mode)     |                       |
|                 |  /data/keepup.db        |                       |
|                 +------------+------------+                       |
|                              |                                    |
|                              v                                    |
|             +---------------------------------+                   |
|             |      Stateful Alert Engine      |                   |
|             |  Discord | Slack | HTTP Webhook |                   |
|             +---------------------------------+                   |
+-------------------------------------------------------------------+