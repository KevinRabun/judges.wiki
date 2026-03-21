# Judges Panel

**Judges Panel** is an open-source MCP server that provides **45 specialized judges** to evaluate AI-generated code — acting as an independent quality gate regardless of which project is being reviewed.

It combines **deterministic pattern matching & AST analysis** (instant, offline, zero LLM calls) with **LLM-powered deep-review prompts** that let your AI assistant perform expert-persona analysis across all 45 domains.

[![npm](https://img.shields.io/npm/v/@kevinrabun/judges)](https://www.npmjs.com/package/@kevinrabun/judges)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tests](https://img.shields.io/badge/tests-2481-brightgreen)](https://github.com/KevinRabun/judges/actions)

---

## Why Judges?

AI code generators (Copilot, Cursor, Claude, ChatGPT, etc.) write code fast — but they routinely produce insecure defaults, missing auth, hardcoded secrets, and poor error handling. Human reviewers catch some of this, but nobody reviews 44+ dimensions consistently.

**Judges doesn't replace linters** — it covers the dimensions linters don't: authentication strategy, data sovereignty, cost patterns, accessibility, framework-specific anti-patterns, and architectural issues across multiple files.

---

## The 45 Judges

Each judge is a domain expert covering a distinct area of code quality:

| Domain | Judges |
|---|---|
| **Security** | Security, Cybersecurity, Authentication, Data Security, Logging Privacy |
| **Code Quality** | Error Handling, Maintainability, Code Structure, Software Practices, Logic Review, Over-Engineering |
| **Architecture** | API Design, API Contract, Scalability, Reliability, Concurrency, Caching, Database |
| **Cloud & Infra** | Cloud Readiness, Configuration Management, Portability, IaC Security, CI/CD, Observability |
| **Performance** | Performance, Cost Effectiveness, Rate Limiting |
| **Compliance** | Compliance, Data Sovereignty, Ethics & Bias |
| **User-Facing** | Accessibility, Internationalization, UX, Documentation |
| **AI-Specific** | AI Code Safety, Hallucination Detection, Agent Instructions, Framework Safety, Intent Alignment, Model Fingerprint, Multi-Turn Coherence |
| **Testing & Dependencies** | Testing, Dependency Health, Backwards Compatibility |
| **Meta** | False Positive Review |

---

## Key Features

- **200+ deterministic auto-fix patches** — instant, offline, zero LLM cost
- **Plain-language findings** with What / Why / Next for every issue
- **SARIF output** — upload directly to GitHub Code Scanning
- **MCP native** — works inside VS Code Copilot, Claude Desktop, Cursor, and any MCP client
- **GitHub Actions integration** — zero-config CI with `KevinRabun/judges@main`
- **VS Code extension** — inline diagnostics, quick-fixes, and `@judges` chat participant
- **App Builder Workflow** — release decisions, risk summaries, and prioritized remediation
- **Public repo reporting** — clone any repo and generate a full tribunal report
- **Docker support** — evaluate code without installing Node.js

---

## Quick Start

```bash
# Install globally
npm install -g @kevinrabun/judges

# Evaluate any file
judges eval src/app.ts

# Single judge
judges eval --judge cybersecurity server.ts

# SARIF output for CI
judges eval --file app.ts --format sarif > results.sarif

# List all 45 judges
judges list
```

Or use as an MCP server with any compatible client:

```json
{
  "command": "npx",
  "args": ["-y", "@kevinrabun/judges"]
}
```

---

## Benchmark Results

The deterministic benchmark suite (L1) tests all 45 judges across **1,048 test cases** — including 191 clean-code false-positive tests.

| Metric | Result |
|---|---|
| **Overall Grade** | 🟢 **A** |
| **F1 Score** | 90.9% |
| **Precision** | 99.8% |
| **Recall** | 83.4% |
| **Test Suite** | 2,481 tests passing |

👉 **[View the full Benchmark Report](Benchmark-Report)**

---

## Resources

- [GitHub Repository](https://github.com/KevinRabun/judges)
- [npm Package](https://www.npmjs.com/package/@kevinrabun/judges)
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=kevinrabun.judges-panel)
- [API Reference](https://github.com/KevinRabun/judges/blob/main/docs/api-reference.md)
- [Plugin Guide](https://github.com/KevinRabun/judges/blob/main/docs/plugin-guide.md)
- [Migration Guides](https://github.com/KevinRabun/judges/blob/main/docs/migration-guides.md)
- [JetBrains Setup](https://github.com/KevinRabun/judges/blob/main/docs/jetbrains-setup.md)
