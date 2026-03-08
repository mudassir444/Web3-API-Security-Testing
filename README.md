# 🛡️ Web3 API Testing & Security Validation

[![API Tests](https://github.com/mudassir444/Web3-API-Security-Testing/actions/workflows/api-security.yml/badge.svg)](https://github.com/mudassir444/Web3-API-Security-Testing/actions)
[![Newman](https://img.shields.io/badge/Tested%20With-Newman-FF6C37?logo=postman&logoColor=white)](https://learning.postman.com/docs/collections/using-newman-cli/command-line-integration-with-newman/)
[![OWASP ZAP](https://img.shields.io/badge/Security-OWASP%20ZAP-00549A?logo=owasp&logoColor=white)](https://www.zaproxy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Complete validation suite for Web3 APIs, RPC Nodes, and Smart Contract endpoints.** Combines Postman/Newman functional testing with OWASP ZAP active security vulnerability scanning.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Test Coverage](#test-coverage)
- [Getting Started](#getting-started)
- [Running Tests](#running-tests)
- [Security Scanning (ZAP)](#security-scanning-zap)
- [CI/CD Pipeline](#cicd-pipeline)

---

## 🔍 Overview

Web3 APIs are high-value targets. This repository ensures endpoints are structurally sound and secure against attack.

**Technologies Used:**
- **Postman / Newman:** Functional endpoint validation, schema checks, and state tests.
- **OWASP ZAP:** DAST (Dynamic Application Security Testing) for rate limits, injections, and exposures.
- **Node.js:** Test orchestration and ZAP API interfacing.
- **GitHub Actions:** Nightly regression & security CI/CD.

---

## 📁 Project Structure

```text
Web3-API-Security-Testing/
├── postman/
│   ├── collections/
│   │   └── web3-api.json         # Core Test Suite (RPC, Wallets, DEX)
│   └── environments/
│       └── test.json             # Environment vars (Node URLs, Tokens)
├── scripts/
│   └── zap-scan.js               # ZAP API orchestrator
├── .github/workflows/
│   └── api-security.yml          # GitHub Actions CI pipeline
├── reports/                      # Generates HTML/XML metrics
├── .env.example
├── package.json
└── README.md
```

---

## 🧪 Test Coverage

### Functional Tests
1. **RPC Node Validation**: Validates `eth_blockNumber`, `eth_chainId`, and hex payload compliance.
2. **Wallet Endpoints**: Checks ERC-20 token parsing, numeric precision, and transaction arrays.
3. **DEX Endpoints**: Validates swap routing computations, price impact calculations, and gas estimation formatting.

### Security Tests
1. **Injection Vectors**: Submits SQL/NoSQL payloads to user-queried endpoints mapping to off-chain DBs.
2. **Rate Limiting Checks**: Validates presence of `X-RateLimit-*` headers to prevent DoS.
3. **ZAP Active Scan**: Automated crawl traversing endpoints looking for XSS, misconfigurations, and header exposures.

---

## 🚀 Getting Started

```bash
git clone https://github.com/mudassir444/Web3-API-Security-Testing.git
cd Web3-API-Security-Testing
npm install
cp .env.example .env
# Edit .env to add your ZAP key, API tokens, and target RPC node
```

---

## 🏃‍♂️ Running Tests

### Run Functional API Tests (Newman)
```bash
# Run tests and generate HTML Extra report
npm run test:api

# Open the report in browser
npm run report:open
```

### Run Security Scans (OWASP ZAP)
*Note: Ensure ZAP is running locally on port 8080.*
```bash
npm run test:security
```

### Run Full Pipeline Locally
```bash
npm run test:all
```

---

## ⚙️ CI/CD Pipeline
The included GitHub Action (`api-security.yml`) performs:
1. Setup Node.js.
2. Newman CI run exporting JUnit XML.
3. Official `zaproxy/action-baseline` triggering a headless dockerized OWASP ZAP scan against the target.
4. Artifact uploads of all HTML and XML metrics.

---

## 👤 Author
**mudassir444** — Security Auditing & QA Validation
