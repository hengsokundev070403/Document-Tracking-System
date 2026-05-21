# Enterprise Document Tracking System (DTS)
### National Election Committee — General Secretariat

> **Notice:** Due to government security policies and intellectual property restrictions, the source code for this application is strictly confidential. This repository serves as a technical case study documenting the system architecture, security implementation, and engineering decisions I made as the sole developer and architect.

---

## Project Overview

The Document Tracking System (DTS) is an enterprise-grade web application built to replace a legacy MS Access offline workflow at the National Election Committee (NEC) of Cambodia. It digitizes the full lifecycle of confidential administrative documents — from registration through routing, approval, and archival — with a complete audit trail, real-time updates.

**Status:** Live (Staging Phase — active end-user acceptance testing)
**Stack:** Vue 3 · Node.js / Express · MongoDB · Docker · Nginx · Cloudflare

---

## System Architecture

The entire stack is containerized with Docker Compose and separated into isolated staging and production environments, served through Cloudflare for DNS, SSL, and Zero Trust access control.

```
                        ┌─────────────────────────────────────────────┐
                        │              Cloudflare Network              │
                        │   DNS · SSL/TLS · Zero Trust · DDoS Shield  │
                        └──────────────────────┬──────────────────────┘
                                               │
                        ┌──────────────────────▼──────────────────────┐
                        │            Linux Production Server          │
                        │                                             │
                        │  ┌─────────┐  ┌─────────┐  ┌───────────┐    │
                        │  │  Nginx  │  │ Vue 3   │  │ Node.js / │    │
                        │  │ Reverse │──│ (Vite)  │  │ Express   │    │
                        │  │  Proxy  │  │ SPA     │  │ REST API  │    │
                        │  └─────────┘  └─────────┘  └─────┬─────┘    │
                        │                                   │         │
                        │  ┌─────────────┐  ┌──────────────▼──────┐   │
                        │  │   MongoDB   │  │       MinIO         │   │
                        │  │ Replica Set │  │  Object Storage     │   │
                        │  │             │  │  (PDF · IMG · DOCX) │   │
                        │  └─────────────┘  └─────────────────────┘   │
                        │                                             │
                        │  ┌──────────────────────────────────────┐   │
                        │  │         Monitoring Stack             │   │
                        │  │  Prometheus · Grafana · cAdvisor     │   │
                        │  │  Node Exporter · Winston Logging     │   │
                        │  └──────────────────────────────────────┘   │
                        └─────────────────────────────────────────────┘
```

---

## Core Features

### Document Lifecycle Management
- End-to-end tracking of documents from initial registration to completion, with status transitions (Pending → Completed → Rejected)
- Real-time location tracking — every document has a current `entity_in_charge`, updated live as it moves between departments
- Soft-delete with full restore capability; no data is permanently destroyed without authorization
- Pagination and server-side search/filtering across all document records

### Real-Time Updates
- WebSocket integration (Socket.io) pushes live document state changes to all connected clients — no manual refresh required

### Notification & Automation
- A Telegram Bot integration automatically notifies the designated group when a document remains in a PENDING state for over 48 hours
- Scheduled via Node.js cron jobs running server-side

### File Management
- Secure file upload supporting PDF, Word, Excel, JPG, and PNG (up to 100MB per file)
- All files are stored in **MinIO** (self-hosted S3-compatible object storage)
- Files are **never publicly accessible via URL** — every download is streamed through the backend after permission verification
- Searchable by filename and filterable by year in a dedicated Digital Library view

### Report Generation
- Summary dashboard with charts (document volume, status breakdown)
- Excel export for Incoming, Outgoing reports
- All report access is permission-gated

---

## Security Architecture

### Authentication & Session Management
- **Stateful JWT hybrid:** Access tokens handle fast, stateless authorization; refresh tokens are bound to a physical `SESSION` record in MongoDB
- **Ghost cookie defense:** Stateful sessions prevent browser tab-restore from resurrecting expired authentication states
- **TTL-based expiry:** Session lifetime is dynamically managed via MongoDB TTL indexes, adjusted per user "Remember Me" preference
- **2FA via Authenticator App (TOTP):** Users can enable Time-based One-Time Password (RFC 6238) two-factor authentication using apps like Google Authenticator

### Role-Based Access Control (RBAC) with Permission Dependency Engine
Granular, string-based permissions (e.g. `document.update`, `role.assign`, `audit.read`) are grouped into roles and assigned to users. A custom **Permission Dependency Resolver** automatically inherits foundational permissions to prevent UI lockouts — granting `document.update` implicitly grants `document.read` where required.

| Role | Level | Capabilities |
|---|---|---|
| Super Admin | — | Full system access, user and role management |
| Admin | — | Master data configuration, user accounts |
| Office Chief | L2 | Operational + correction, soft-delete |
| Staff | L1 | Entry, update, upload — no delete |

Equal-rank editing between admin-tier users is strictly prohibited to prevent internal privilege abuse.

### Blockchain-Inspired Tamper-Evident Audit Log
The most critical security feature. Every sensitive action (login, delete, status change, role modification) creates an `AUDIT_LOG` record containing:
- A cryptographic **hash** of the current record's data
- The **previousHash** — linking it to the prior record in the chain

This means if any historical record is tampered with — even by a database administrator with direct access — the hash chain breaks and the data integrity violation is immediately detectable. This was an explicit requirement to guard against internal sabotage.

### Perimeter Defense
- **Rate limiting** (`express-rate-limit`) against brute-force and DDoS
- **HTTP security headers** via Helmet (CSP, anti-clickjacking, X-Content-Type-Options)
- **NoSQL injection prevention** — sanitized inputs on all database queries
- **CSRF protection** on all mutating endpoints
- **OWASP ZAP penetration testing** — automated scans successfully validated rate limiters and headers against simulated high-volume attack payloads (HTTP 429 confirmed)

---

## Infrastructure & DevOps

### Containerization
- Full stack containerized with **Docker Compose** across separate `staging` and `production` configurations
- Services: frontend, backend, MongoDB (replica set), MinIO, Nginx, cloudflared, monitoring stack

### Cloudflare Zero Trust
- All traffic routed through Cloudflare for DNS, SSL termination, and DDoS protection
- **Browser-rendered SSH terminal** via Cloudflare Zero Trust tunnel — allows authorized developers to access the server terminal through a web browser, bypassing corporate firewall restrictions (Fortinet/SSL DPI), secured by OTP email verification

### Monitoring Stack
- **Prometheus** — scrapes time-series metrics from the server and Node.js application
- **cAdvisor** — tracks per-container CPU, RAM, and network I/O in real time
- **Grafana** — dashboards for proactive system health monitoring and alerting
- **Winston** — centralized structured application logging

### Automated Backups
- Nightly `mongodump` at 23:00 via cron job
- 30-day retention policy with rotation
- Backup logs captured for audit trail

### CI/CD
- GitHub Actions pipeline for automated build validation on push

---

## Engineering Challenges

**Challenge: Audit Integrity for a Government System**
The client required that even privileged database administrators could not silently tamper with historical logs. I designed a blockchain-inspired hash-chain audit system where every log entry cryptographically links to the previous one.

**Challenge: Permission Inheritance Without Role Lockouts**
A pure permission check would silently block users from loading data they needed to see in order to perform their permitted actions. I built a Permission Dependency Resolver that automatically infers and injects read-access permissions wherever a write permission is granted, ensuring the UI is always consistent with what the API allows.

**Challenge: Secure File Access at Scale**
Storing government documents in a publicly accessible directory was unacceptable. I deployed MinIO as a self-hosted object storage layer and routed every file request through backend permission middleware, ensuring that no file URL can be accessed without a valid, authorized session — regardless of whether someone knows the path.

---

## Data Model Highlights

| Collection | Purpose |
|---|---|
| `documents` | Core document registry with full metadata, attachments array, soft-delete |
| `operation_logs` | Human-readable workflow timeline (who moved what, where, and when) |
| `audit_logs` | Immutable, hash-chained security log for all critical system actions |
| `sessions` | Stateful refresh token store with TTL-based expiry |
| `users / roles` | RBAC identity layer with granular permission strings |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vue 3, Vite, Pinia, Vue Router |
| Backend | Node.js, Express.js |
| Database | MongoDB (Replica Set), Mongoose |
| File Storage | MinIO (self-hosted S3-compatible) |
| Real-Time | Socket.io (WebSockets) |
| Auth | JWT, TOTP (2FA), bcrypt |
| Infrastructure | Docker, Docker Compose, Nginx, Linux (Ubuntu) |
| Network | Cloudflare Tunnel, Cloudflare Zero Trust |
| Monitoring | Prometheus, Grafana, cAdvisor, Node Exporter |
| Logging | Winston |
| Security Testing | OWASP ZAP |
| CI | GitHub Actions |
