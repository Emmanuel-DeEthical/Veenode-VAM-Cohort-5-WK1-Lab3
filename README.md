# Week 1 · Lab 3: Follow an Incident from Alert to Recovery

**Author:** Afunanya Emmanuel Chukwuebuka  
**Track:** VAM-Cohort-5 · Foundation  
**Result:** 80/80 (Passed — Attempt 1, Gold Medal)  
**Date:** 20 Dec 2026  

## Overview
Offline incident-reconstruction lab for a fictional teaching portal outage. Focused on building the response timeline, mapping cybersecurity roles, preserving chain of custody (`EV-105`), and separating confirmed facts from unverified attribution.

## Files
- [`worksheet.md`](./worksheet.md) — Full analyst notes and evidence mapping.
- [`proof-80-80.png`](./proof-80-80.png) — Week 1 Lab 3 result (80/80 Gold Medal).

  - ## Proof of Completion
![Week 1 Lab 3 Result — 80/80 Gold Medal](./proof-80-80.png)

## Incident & Custody Flow

```mermaid
flowchart LR
    T[Timeline: T01 9:00 Alert → T02 9:05 INC-105<br/>→ T03 9:12 Isolate → T04 09:25 Restore] --> R[Roles: SOC Triage & Telemetry<br/>GRC Risk & Accountability]
    R --> E[Custody: EV-105 portal.log<br/>09:07 Ada read-only → 09:15 Ben]
    E --> S[Scope & Facts: CHG-105 Rollback Only<br/>Attacker Attribution: No / Under Review]
