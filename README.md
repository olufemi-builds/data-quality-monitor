# Data Quality Monitor

A practical data-quality validation application prototype built for Microsoft Fabric.

Data Quality Monitor provides a workspace for managing validation rules, running data-quality checks, investigating failed records, and reviewing validation results.

**Built by:** Olufemi Olamoyegun  
**Version:** 1.0.0

**Live application:** [Open Data Quality Monitor](https://legal-flame-e535066b79-southafricanorth.webapp.fabricapps.net)

**Community discussion:** [Data Quality Monitor – Microsoft Fabric Community](https://community.fabric.microsoft.com/discussions/pbi_fabricappgallery/data-quality-monitor-%E2%80%93-a-practical-data-quality-validation-app-for-microsoft-fab/5405401)

![Data Quality Monitor demo](./Data%20Days%20Fabric%20App.gif)

## Overview

Data Quality Monitor demonstrates how data-quality checks can be organized into configurable rules, validation runs, and actionable issues.

The current prototype uses a synthetic retail operations dataset containing 12 records. Users can enable or disable validation rules, execute checks, inspect failed records, and mark identified issues as resolved.

## Features

### 1. Quality Rules Management

- Seven configurable validation rules.
- Rules covering completeness, uniqueness, validity, and consistency.
- Ability to enable or disable individual rules.

### 2. Data Validation

- Executes enabled rules against the synthetic dataset.
- Calculates a quality score for each validation run.
- Reports passed and failed checks.
- Displays validation results for investigation.

With all seven rules enabled, each run evaluates 84 checks across 12 records.

The demonstration produces the following example result:

| Metric | Result |
|---|---:|
| Records evaluated | 12 |
| Active rules | 7 |
| Total checks | 84 |
| Passed checks | 77 |
| Failed checks | 7 |
| Quality score | 92% |

The quality score is calculated from the validation results and is not a fixed or permanently stored value.

### 3. Issue Investigation

- Identifies problematic records and fields.
- Classifies findings by severity: Critical, High, and Medium.
- Displays failed values and validation messages.
- Allows users to mark identified issues as resolved.

### 4. Validation History

- Displays individual validation runs.
- Shows quality scores, passed checks, and failed checks.
- Allows users to review results from runs during the current session.

## Technology Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- Lucide React
- Microsoft Rayfin packages and Fabric application architecture

The application uses Microsoft's Rayfin-based architecture for its Fabric application foundation and authentication integration.

## Architecture and Source Files

The main application-specific implementation is organized around the following files:

| File | Responsibility |
|---|---|
| `packages/frontend/src/components/quality-workspace.tsx` | Main quality-monitoring workspace and user interactions |
| `packages/frontend/src/lib/quality-demo.ts` | Synthetic dataset, validation rules, and validation logic |
| `packages/frontend/src/App.tsx` | Application entry point and app composition |

## Getting Started

### Prerequisites

- Node.js compatible with the installed Vite and Rayfin tooling.
- npm.
- Access to the Microsoft Rayfin development tooling and any required Fabric authentication.

### Installation

Clone the repository:

```bash
git clone https://github.com/olufemi-builds/data-quality-monitor.git
cd data-quality-monitor
