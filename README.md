<h1 align="center">🫍 ORCA</h1>

<p align="center">
  <strong>Local-First Autonomous White-Box Security Auditor</strong><br>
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

**Orca** is a desktop white-box security auditing workbench developed by **SNR Labs** for application security engineers, red and blue teams, and professional white-box assessment engagements.

Instead of stopping at noisy static alerts, Orca combines **code-level analysis**, **isolated local Docker sandbox verification**, **modular OWASP ASVS skill packs**, and **real-time Human-in-the-Loop steering**. Every reported finding is backed by concrete runtime proof rather than guesswork.

> **Design & Philosophy Credits**
> - **Workbench UI & Visual Ergonomics:** Inspired by **Vigolium** for its warm high-contrast dark workbench typography, dense live telemetry, and keyboard-friendly investigation workflow.
> - **Autonomous Verification Mindset:** Inspired by **Artex** for moving beyond static pattern matching into hypothesis-driven, sandbox-verified white-box auditing.

---

## Why Orca?

Most security tools force a tradeoff between **shallow static scanners** (fast, yet prone to high false-positive rates) and **cloud-only AI platforms** (requiring proprietary source code to be uploaded to external infrastructure).

Orca is built on four core principles:

1. **Local-First with Zero Source Code Uploads**
   Your repositories stay on your own machine. Runtime verification runs strictly inside ephemeral, target-locked local Docker sandboxes.
2. **Evidence-Backed Findings Without Alert Fatigue**
   Every confirmed finding requires verifiable runtime proof, dramatically reducing false positives before anything enters your report.
3. **Live Human-in-the-Loop Steering**
   Security engineers remain in full control. Inspect live HTTP traffic, guide active verification workers in real time through **Operator Chat**, add custom targets mid-audit, or keep the sandbox alive for deeper manual follow-up.
4. **Built for Real Engineering & Consulting Teams**
   Import targets from **GitHub**, **any Git URL** (GitLab, Bitbucket, Gitea, or self-hosted Git), **local folders**, or **`.zip` source archives**, then export structured Markdown, HTML, or PDF reports.

---

## Feature Comparison

| Capability | Static Scanners (SAST) | Vigolium / Artex Class Workbenches | **🫍 Orca (SNR Labs)** |
| :--- | :---: | :---: | :---: |
| **Desktop Workbench UI** | CLI / Web only | Specialized workbench UI *(inspired Orca UI)* | Native cross-platform desktop app (**macOS & Windows**) |
| **Autonomous White-Box Verification** | Static rules only | Hypothesis-driven AI auditing *(inspired Orca flow)* | Multi-stage triage + isolated local Docker verification |
| **Live Human-in-the-Loop Steering** | None | Limited / post-run only | **Real-time Operator Chat** (steer checks, add targets, hold sandbox) |
| **Modular Skill Registry** | Fixed rule sets | Built-in prompts | **112 modular OWASP ASVS packs** (`12 Core` free + `100 Pro` cloud-synced) |
| **Repository Sources** | Local / CI | GitHub / Local | **GitHub + Generic Git URL (GitLab, Bitbucket, self-hosted) + Local + `.zip`** |
| **Source Code Privacy** | Local | Often cloud-hosted | **100% local execution** with automatic ephemeral sandbox cleanup |
| **Evidence-Driven Reporting** | Raw alerts | Structured findings | Proof-backed reports with HTTP transcripts, patch diffs, and MD/HTML/PDF export |

---

## Key Features

- **Multi-Stack Coverage:** Supports modern and legacy web stacks including Laravel, PHP, Next.js, React, Node.js, TypeScript, Go, Rust, Python Django, FastAPI, Java Spring Boot, ASP.NET Core, and Ruby on Rails.
- **Modular OWASP ASVS Skill Registry:** Powered by [orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills), providing **12 Core** baseline skills alongside **100 Pro** advanced verification packs covering business logic, enterprise SaaS, multi-tenant isolation, authentication, SSO, JWT, APIs, GraphQL, gRPC, cloud runtime secret hygiene, and framework internals.
- **Interactive Live Audit Workbench:** Combines real-time execution transcripts, an HTTP request and response inspector, attack surface mapping, container logs, and live **Operator Chat** in one workspace.
- **Cross-Platform Desktop Experience:** Native dark-mode desktop builds for **macOS** and **Windows**, supporting Docker Desktop as well as lightweight WSL2 Docker Engine setups.

---

## Availability & Access

Orca is currently in **private internal rollout** at **SNR Labs**, supporting internal security research and white-box security assessment engagements.

- **Website:** [snrlabs.ai.id](https://snrlabs.ai.id/)
- **Public Skill Registry:** [SNR-Labs/orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills)
- **Organization:** [github.com/SNR-Labs](https://github.com/SNR-Labs)
- **Inquiries & White-Box Assessments:** Open an issue in this repository, reach out via GitHub, or contact us at [contact@snrlabs.ai.id](mailto:contact@snrlabs.ai.id).

---

## Responsible Use

Orca is designed strictly for **authorized defensive security auditing, code review, and white-box verification** in controlled environments. Users are solely responsible for ensuring they hold explicit written permission before auditing any codebase or system.

---

<p align="center">
  <sub>© 2026 <strong>SNR Labs</strong> · Defensive Security Research &amp; Tooling</sub>
</p>
