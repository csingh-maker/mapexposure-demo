# MapExposure — Portfolio Overview

[Project website: mapexposure.ai](https://mapexposure.ai)

MapExposure is an AI-assisted vulnerability and exposure management platform I built to address a practical security operations problem: teams often have scanner and endpoint security data, but still spend considerable time identifying affected assets, deciding what to fix first, and preparing reports.

## What the platform does

- Consolidates vulnerability and exposure information from existing security tools and threat intelligence feeds.
- Correlates CVEs, known exploited vulnerabilities and security advisories with asset exposure.
- Tracks remediation, overdue findings, SLA compliance and zero-day response activities.
- Provides dashboards and evidence for management reporting and security compliance reviews.

## How I used AI

I used Claude Code as a development assistant to help build, troubleshoot and test the application. I also integrated AI-assisted advisory analysis to help interpret public vulnerability information and draft remediation guidance. Risk scoring and prioritization use defined rules rather than relying on unverified model-generated scores. AI output is treated as a draft and requires validation.

## Technical approach

- **Application and services:** JavaScript, Node.js, HTML and CSS
- **Automation and integrations:** Python, shell scripting and APIs
- **AI development:** Claude Code and model integrations
- **Delivery and quality:** GitHub Actions, automated tests and separate deployment environments

### High-level workflow

```mermaid
graph LR
  A[Scanner and endpoint data] --> C[Data normalization]
  B[Public threat intelligence] --> C
  C --> D[Rule-based prioritization]
  B --> E[AI-assisted advisory review]
  D --> F[Dashboards and remediation tracking]
  E --> F
```

## About this repository

This public repository is a portfolio overview, not the production application or an open-source release. The application source code remains private. No employer or customer data, credentials, internal configurations or production access are provided here.

A product walkthrough and technical discussion can be provided on request.
