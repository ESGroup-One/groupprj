# National Student Placement System (NSPS)

The **National Student Placement System (NSPS)** is a secure, unified digital ecosystem designed to streamline the end-to-end tertiary education admission and scholarship application lifecycle for students in Bhutan. Moving away from fragmented, information-scattered announcement models, NSPS acts as a single source of truth for higher education management.

The core technical differentiator of NSPS is its **Concurrency-Controlled State Machine Engine**. Utilizing system-level single-placement locks, the platform automatically deactivates secondary applications across cross-institutional boundaries immediately upon an official selection confirmation, eliminating seat hoarding and double-allocation anomalies.

---

## Live Demo & Links

* **Live Site:** https://nsps-swxy.onrender.com
* **Sprint Board / Project Progress:** [GitHub Project Tracking](https://github.com/orgs/ESGroup-One/projects/2)
* **Organization Repository:** [ESGroup-One GitHub Ecosystem](https://github.com/ESGroup-One)

---

## Core Features & Pipelines

### Student Module
* **Identity-Linked Authentication:** Instant registration mapped using valid unique RUB Index Numbers.
* **Automated Data Fetching:** Profile demographic attributes and academic metrics are automatically pulled as read-only fields to eliminate fraudulent grade manipulation.
* **Smart Course Discovery & Matching:** Multi-faceted search interface providing live merit scores and customized eligibility lookups.

### College Administration Module
* **Institutional Data Pipeline:** Full control over course specifications, intake limits, target thresholds, and strict application milestones.
* **Status Management Workflows:** Granular pipeline state controls allowing institutional administrators to securely advance student applications (e.g., *Submitted* $\rightarrow$ *Shortlisted* $\rightarrow$ *Interviewed* $\rightarrow$ *Selected*).

### Super Admin Dashboard
* **Ecosystem Integrity Control:** Administrative capabilities to inspect site metadata metrics, safely register authentic participating colleges, and oversee system user states.

---

## System Architecture

The platform architecture implements a distributed **Microservices Architecture pattern** to guarantee resilient operational fault isolation, rapid build steps, and modular scaling boundaries.

```mermaid
graph TD
    Client[Vite + React Frontend] -->|HTTPS Requests| Gateway[Spring Boot API Gateway]
    Gateway -->|JWT Validate & Route| AuthSvc[Authentication Service]
    Gateway -->|Route| RegistrySvc[Registry Service]
    Gateway -->|Route| PlacementSvc[Placement & Repository Service]
    
    AuthSvc --> MongoDB[(MongoDB Instance)]
    RegistrySvc --> MongoDB
    RepositorySvc --> MongoDB
    PlacementSvc --> MongoDB
