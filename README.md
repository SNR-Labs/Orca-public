<h1 align="center">🐋 ORCA</h1>

<p align="center">
  <strong>Local First Autonomous White Box Security Auditor</strong><br>
  Built by <a href="https://github.com/SNR-Labs"><strong>SNR Labs</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-0d1117?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Mode-Local--First%20Sandbox-2ea043?style=flat-square" alt="Local-First" />
  <img src="https://img.shields.io/badge/Skills-12%20Core%20%2B%20100%20Pro-58a6ff?style=flat-square" alt="Skills" />
  <img src="https://img.shields.io/badge/Focus-Defensive%20White--Box%20Auditing-b91c1c?style=flat-square" alt="Focus" />
</p>

---

## Overview

**Orca** is a desktop white box security auditing workbench developed by **SNR Labs** for application security engineers, red & blue teams, and professional white box assessment engagements.

Instead of stopping at noisy static alerts, Orca combines **code level analysis**, **isolated local Docker sandbox verification**, **modular OWASP ASVS skill packs**, and **live human-in-the-loop steering** so every confirmed finding is backed by concrete runtime proof rather than guesswork.

> **Design & Philosophy Credits**
> - **Workbench UI & Visual Ergonomics:** Inspired by **Vigolium** warm high-contrast dark workbench typography, dense live telemetry, and keyboard friendly inspection workflows.
> - **Autonomous Verification Mindset:** Inspired by **Artex** moving beyond static pattern matching toward hypothesis-driven, sandbox-verified white-box auditing.

---

## Why Orca?

Most security tools force a tradeoff between **shallow static scanners** (fast, high false-positive rate) and **cloud-only AI platforms** (requiring you to upload proprietary source code to external infrastructure).

Orca is engineered around four core principles:

1. **Local-First & Zero Source Upload**
   Your repositories stay on your own machine. Runtime verification happens strictly inside ephemeral, target-locked local Docker sandboxes.
2. **Evidence-Backed Findings, Not Alert Fatigue**
   Every confirmed finding requires verifiable runtime evidence reducing false positives dramatically before anything reaches your report.
3. **Human-in-the-Loop Live Steering**
   Security engineers stay in control. You can inspect live HTTP traffic, guide active verification workers in real time via **Operator Chat**, inject custom targets mid-audit, or hold the sandbox for deeper follow up investigation.
4. **Built for Real World Engineering & Consulting Teams**
   Import targets from **GitHub**, **any Git URL** (GitLab, Bitbucket, Gitea, self-hosted Git), **Local Folders**, or **`.zip` source archives**, and export structured Markdown, HTML, or PDF reports.

---

## High-Level Comparison

| Capability | Static Scanners (SAST) | Vigolium / Artex-Class Workbenches | **🐋 Orca (SNR-Labs)** |
| :--- | :---: | :---: | :---: |
| **Desktop Workbench UI** | CLI / Web only | Focused workbench UI *(inspiration for Orca's UI)* | Native cross-platform desktop app (**macOS & Windows**) |
| **Autonomous White-Box Verification** | Static rules only | Hypothesis-driven AI auditing *(inspiration for Orca's flow)* | Multi-stage triage + isolated local Docker verification |
| **Live Human-in-the-Loop Steering** | — | Limited / post-run | **Real-time Operator Chat** (steer active checks, add targets, hold sandbox) |
| **Modular Skill Registry** | Fixed rule sets | Built-in prompts | **112 modular OWASP ASVS packs** (`12 Free Core` + `100 Pro` cloud-synced) |
| **Repository Sources** | Local / CI | GitHub / Local | **GitHub + Universal Git URL (GitLab/Bitbucket/Self-Hosted) + Local + `.zip`** |
| **Source Code Privacy** | Local | Often cloud-hosted | **100% local execution** with ephemeral sandbox cleanup |
| **Proof-Driven Reporting** | Raw alerts | Structured findings | Evidence-backed findings with HTTP records, remediation diffs, and MD/HTML/PDF export |

---

## Key Capabilities

- **Multi-Stack Coverage** Supports modern and legacy web stacks including Laravel/PHP, Next.js/React, Node.js/TypeScript, Go, Rust, Python (Django/FastAPI), Java Spring Boot, ASP.NET Core, and Ruby on Rails.
- **Modular OWASP ASVS Skill Registry** Powered by [orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills): **12 Core** baseline skills and **100 Pro** advanced verification packs covering Business Logic, Enterprise SaaS, Multi-Tenant Isolation, Auth/SSO/JWT, API/GraphQL/gRPC, Cloud/Runtime Secret Hygiene, and Framework Internals.
- **Interactive Live Audit Workbench** Real time transcript, HTTP request/response inspector, attack surface map, container logs, and live **Operator Chat**.
- **Cross-Platform Desktop Experience** Native dark-mode desktop builds for **macOS** and **Windows** (with native Docker Desktop or lightweight WSL2 Docker Engine support).

---

## Availability & Access

Orca is currently in **private internal rollout** at **SNR Labs** and is used to power our internal security research and white box security assessment engagements.

- **Public Skills Registry:** [SNR-Labs/orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills)
- **Organization:** [github.com/SNR-Labs](https://github.com/SNR-Labs)
- **Inquiries & White Box Security Assessments:** Open an issue in this repository or reach out to the **SNR Labs** team via GitHub.

---

## Responsible Use

Orca is designed strictly for **authorized defensive security auditing, code review, and white-box verification** in controlled environments. Users are solely responsible for ensuring they have explicit authorization before auditing any codebase or system.

---

<p align="center">
  <sub>© 2026 <strong>SNR-Labs</strong> · Defensive Security Research &amp; Tooling</sub>
</p>
