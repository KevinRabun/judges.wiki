# Judges Panel — Benchmark Report

> Auto-generated on 2026-03-19T14:57:59.847Z · v3.117.7

## How to Read This Report

The Judges Panel uses a **dual-layer architecture** for code analysis:

### Layer 1 — Deterministic Analysis (Pattern Matching)
The first layer uses deterministic evaluators — regex patterns, AST analysis, and heuristic
rules — to identify code issues instantly, offline, and with zero LLM costs. Each of the 45
judges has a built-in `analyze()` function that scans code for known patterns. This layer is:
- **Fast** — millisecond response times
- **Reproducible** — same input always produces the same output
- **Free** — no API calls or external dependencies

Layer 1 is benchmarked on every commit via automated CI.

### Layer 2 — LLM Deep Review (AI-Powered Prompts)
The second layer uses expert persona prompts served via MCP (Model Context Protocol) to
LLM-based clients like GitHub Copilot and Claude Desktop. When invoked, the calling LLM
applies the judge's evaluation criteria to perform a deeper, context-aware analysis that can
catch issues pattern matching cannot — such as logical flaws, architectural concerns, and
nuanced security vulnerabilities.

Layer 2 is benchmarked periodically by sending test cases to an LLM API and scoring the
results against expected findings. Because LLM outputs are probabilistic, L2 scores may
vary across runs and models.

### Metrics Explained
| Metric | Description |
|--------|-------------|
| **Precision** | Of all findings reported, what percentage are real issues? Higher = fewer false alarms. |
| **Recall** | Of all known issues, what percentage are detected? Higher = fewer missed issues. |
| **F1 Score** | Harmonic mean of precision and recall — the single best indicator of overall accuracy. |
| **Detection Rate** | Percentage of test cases where at least one expected issue was found. |
| **FP Rate** | False Positive Rate — percentage of findings that are not real issues. |
| **Lenient matching** | A finding matches if its rule prefix matches (e.g., CYBER-005 matches expected CYBER-001). |
| **Strict matching** | A finding matches only with the exact rule ID. |

---

## Layer 1 — Deterministic Analysis

| Metric | Value |
|--------|-------|
| Overall Grade | 🟡 **B** |
| Test Cases | 1048 |
| Detection Rate | 87.9% (921/1048) |
| Precision (lenient) | 99.8% |
| Recall (lenient) | 81.3% |
| F1 Score (lenient) | 89.6% |
| Precision (strict) | 99.8% |
| Recall (strict) | 69.3% |
| F1 Score (strict) | 81.8% |
| True Positives | 1215 (strict: 1036) |
| False Negatives | 279 (strict: 458) |
| False Positives | 2 |

## False Positive Rate

**Overall FP Rate: 0.2%**

The false positive rate measures how often the tool flags code that is actually correct.
Lower is better. Industry-standard SAST tools typically range from 20-60% FP rates.

## Detection by Difficulty

| Difficulty | Detected | Total | Rate |
|------------|----------|-------|------|
| easy | 332 | 372 | 89.2% |
| medium | 412 | 469 | 87.8% |
| hard | 177 | 207 | 85.5% |

## Results by Category

| Category | Detected | Total | Precision | Recall | F1 | FP Rate |
|----------|----------|-------|-----------|--------|-----|---------|
| accessibility | 15 | 15 | 100.0% | 93.8% | 96.8% | 0.0% |
| agent-instructions | 6 | 8 | 100.0% | 70.6% | 82.8% | 0.0% |
| agent-security | 13 | 13 | 100.0% | 100.0% | 100.0% | 0.0% |
| ai-code-safety | 24 | 25 | 100.0% | 79.7% | 88.7% | 0.0% |
| ai-dependency-confusion | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| ai-logic-error | 10 | 10 | 100.0% | 76.9% | 87.0% | 0.0% |
| ai-negative | 3 | 3 | 100.0% | 100.0% | 100.0% | 0.0% |
| ai-security | 2 | 2 | 100.0% | 80.0% | 88.9% | 0.0% |
| ai-test-quality | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| api-design | 8 | 9 | 100.0% | 90.9% | 95.2% | 0.0% |
| auth | 41 | 42 | 100.0% | 86.6% | 92.8% | 0.0% |
| backwards-compatibility | 6 | 8 | 100.0% | 80.0% | 88.9% | 0.0% |
| caching | 10 | 11 | 100.0% | 81.5% | 89.8% | 0.0% |
| ci-cd | 4 | 9 | 100.0% | 41.7% | 58.8% | 0.0% |
| cicd | 5 | 6 | 100.0% | 87.5% | 93.3% | 0.0% |
| clean | 189 | 191 | 85.7% | 100.0% | 92.3% | 14.3% |
| cloud | 3 | 6 | 100.0% | 50.0% | 66.7% | 0.0% |
| cloud-readiness | 7 | 8 | 100.0% | 73.3% | 84.6% | 0.0% |
| code-quality | 4 | 4 | 100.0% | 90.0% | 94.7% | 0.0% |
| code-structure | 6 | 9 | 100.0% | 61.5% | 76.2% | 0.0% |
| compatibility | 4 | 4 | 100.0% | 100.0% | 100.0% | 0.0% |
| compliance | 12 | 16 | 100.0% | 78.9% | 88.2% | 0.0% |
| concurrency | 21 | 25 | 100.0% | 85.7% | 92.3% | 0.0% |
| configuration | 10 | 14 | 100.0% | 73.3% | 84.6% | 0.0% |
| cost-effectiveness | 6 | 11 | 100.0% | 57.1% | 72.7% | 0.0% |
| data-security | 11 | 12 | 100.0% | 89.7% | 94.5% | 0.0% |
| data-sovereignty | 8 | 8 | 100.0% | 76.5% | 86.7% | 0.0% |
| database | 15 | 16 | 100.0% | 87.9% | 93.5% | 0.0% |
| dependencies | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| dependency-health | 8 | 9 | 100.0% | 81.8% | 90.0% | 0.0% |
| documentation | 11 | 17 | 100.0% | 72.7% | 84.2% | 0.0% |
| error-handling | 29 | 33 | 100.0% | 89.7% | 94.6% | 0.0% |
| ethics | 4 | 8 | 100.0% | 50.0% | 66.7% | 0.0% |
| ethics-bias | 4 | 8 | 100.0% | 50.0% | 66.7% | 0.0% |
| framework-safety | 11 | 11 | 100.0% | 88.0% | 93.6% | 0.0% |
| framework-security | 2 | 2 | 100.0% | 88.9% | 94.1% | 0.0% |
| hallucination | 16 | 32 | 100.0% | 62.7% | 77.1% | 0.0% |
| hallucination-detection | 7 | 20 | 100.0% | 46.2% | 63.2% | 0.0% |
| iac-security | 32 | 35 | 100.0% | 66.7% | 80.0% | 0.0% |
| injection | 65 | 68 | 100.0% | 89.8% | 94.6% | 0.0% |
| internationalization | 6 | 13 | 100.0% | 42.9% | 60.0% | 0.0% |
| logging-privacy | 11 | 11 | 100.0% | 84.6% | 91.7% | 0.0% |
| maintainability | 13 | 13 | 100.0% | 97.0% | 98.5% | 0.0% |
| observability | 9 | 11 | 100.0% | 79.2% | 88.4% | 0.0% |
| performance | 24 | 24 | 100.0% | 96.9% | 98.4% | 0.0% |
| portability | 9 | 12 | 100.0% | 71.4% | 83.3% | 0.0% |
| rate-limiting | 10 | 12 | 100.0% | 85.7% | 92.3% | 0.0% |
| reliability | 15 | 15 | 100.0% | 89.5% | 94.4% | 0.0% |
| scalability | 13 | 14 | 100.0% | 88.1% | 93.7% | 0.0% |
| security | 114 | 125 | 100.0% | 82.0% | 90.1% | 0.0% |
| software-development | 7 | 7 | 100.0% | 90.0% | 94.7% | 0.0% |
| software-practices | 8 | 9 | 100.0% | 71.4% | 83.3% | 0.0% |
| sovereignty | 3 | 4 | 100.0% | 75.0% | 85.7% | 0.0% |
| structure | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| supply-chain | 1 | 2 | 100.0% | 66.7% | 80.0% | 0.0% |
| testing | 18 | 18 | 100.0% | 100.0% | 100.0% | 0.0% |
| user-experience | 1 | 2 | 100.0% | 33.3% | 50.0% | 0.0% |
| ux | 12 | 12 | 100.0% | 77.8% | 87.5% | 0.0% |
| xss | 10 | 11 | 100.0% | 89.5% | 94.4% | 0.0% |

## Results by Judge

| Judge | Findings | TP | FP | Precision | FP Rate |
|-------|----------|-----|-----|-----------|---------|
| A11Y | 54 | 38 | 7 | 84.4% | 15.6% |
| AGENT | 3 | 3 | 0 | 100.0% | 0.0% |
| AICS | 182 | 64 | 9 | 87.7% | 12.3% |
| API | 204 | 45 | 16 | 73.8% | 26.2% |
| AUTH | 66 | 46 | 1 | 97.9% | 2.1% |
| CACHE | 20 | 11 | 2 | 84.6% | 15.4% |
| CFG | 9 | 2 | 0 | 100.0% | 0.0% |
| CICD | 22 | 4 | 0 | 100.0% | 0.0% |
| CLOUD | 50 | 12 | 1 | 92.3% | 7.7% |
| COMP | 99 | 40 | 4 | 90.9% | 9.1% |
| COMPAT | 26 | 10 | 0 | 100.0% | 0.0% |
| CONC | 75 | 29 | 7 | 80.6% | 19.4% |
| COST | 88 | 31 | 11 | 73.8% | 26.2% |
| CYBER | 410 | 291 | 22 | 93.0% | 7.0% |
| DATA | 187 | 64 | 4 | 94.1% | 5.9% |
| DB | 83 | 35 | 2 | 94.6% | 5.4% |
| DEPS | 24 | 17 | 4 | 81.0% | 19.0% |
| DOC | 132 | 18 | 29 | 38.3% | 61.7% |
| ERR | 131 | 50 | 16 | 75.8% | 24.2% |
| ETHICS | 12 | 9 | 1 | 90.0% | 10.0% |
| FW | 25 | 6 | 1 | 85.7% | 14.3% |
| HALLU | 9 | 7 | 0 | 100.0% | 0.0% |
| I18N | 17 | 9 | 3 | 75.0% | 25.0% |
| IAC | 92 | 74 | 8 | 90.2% | 9.8% |
| INTENT | 55 | 0 | 7 | 0.0% | 100.0% |
| LOGIC | 22 | 10 | 1 | 90.9% | 9.1% |
| LOGPRIV | 43 | 21 | 5 | 80.8% | 19.2% |
| MAINT | 15 | 11 | 2 | 84.6% | 15.4% |
| OBS | 96 | 23 | 5 | 82.1% | 17.9% |
| PERF | 127 | 59 | 13 | 81.9% | 18.1% |
| PORTA | 75 | 27 | 8 | 77.1% | 22.9% |
| RATE | 45 | 14 | 2 | 87.5% | 12.5% |
| REL | 100 | 38 | 5 | 88.4% | 11.6% |
| SCALE | 156 | 45 | 15 | 75.0% | 25.0% |
| SEC | 426 | 228 | 20 | 91.9% | 8.1% |
| SOV | 75 | 28 | 4 | 87.5% | 12.5% |
| STRUCT | 18 | 14 | 3 | 82.4% | 17.6% |
| SWDEV | 25 | 11 | 1 | 91.7% | 8.3% |
| TEST | 69 | 39 | 12 | 76.5% | 23.5% |
| UX | 67 | 18 | 7 | 72.0% | 28.0% |

## Clean Code (False Positive Tests)

These test cases are well-written code that should produce **zero** findings.
Any finding on these cases is a false positive.

| Case | Passed | False Positives |
|------|--------|-----------------|
| clean-code-express | ✅ | none |
| clean-code-python | ✅ | none |
| clean-code-hardened-node | ✅ | none |
| clean-python-fastapi | ✅ | none |
| clean-go-handler | ✅ | none |
| clean-rust-handler | ✅ | none |
| clean-java-spring | ✅ | none |
| clean-csharp-aspnet | ✅ | none |
| clean-ts-utility-lib | ✅ | none |
| clean-terraform-hardened | ✅ | none |
| clean-python-data-script | ✅ | none |
| clean-go-cli-tool | ✅ | none |
| clean-ts-react-component | ✅ | none |
| ruby-secure-controller | ✅ | none |
| php-secure-pdo | ✅ | none |
| kotlin-secure-api | ✅ | none |
| swift-secure-networking | ✅ | none |
| python-secure-api-clean | ✅ | none |
| go-clean-api | ✅ | none |
| java-clean-repository | ✅ | none |
| rust-clean-api | ✅ | none |
| python-clean-auth | ✅ | none |
| csharp-clean-controller | ✅ | none |
| kotlin-clean-service | ✅ | none |
| clean-ruby-rails-controller | ✅ | none |
| clean-php-laravel-controller | ✅ | none |
| clean-kotlin-spring-service | ✅ | none |
| clean-swift-api-client | ✅ | none |
| clean-java-repository | ✅ | none |
| clean-python-dataclass | ✅ | none |
| clean-go-http-middleware | ✅ | none |
| clean-python-pytest-suite | ✅ | none |
| clean-rust-cli-tool | ✅ | none |
| clean-csharp-controller | ✅ | none |
| clean-go-grpc-server | ✅ | none |
| clean-terraform-module | ✅ | none |
| clean-dockerfile-best-practices | ✅ | none |
| clean-typescript-utility-lib | ✅ | none |
| clean-python-fastapi-crud | ✅ | none |
| clean-java-spring-service | ✅ | none |
| clean-node-express-middleware | ✅ | none |
| clean-go-database-repo | ✅ | none |
| clean-python-async-service | ✅ | none |
| clean-kotlin-coroutine-service | ✅ | none |
| clean-ruby-service-object | ✅ | none |
| clean-php-middleware-stack | ✅ | none |
| clean-swift-result-builder | ✅ | none |
| clean-typescript-event-emitter | ✅ | none |
| clean-java-stream-processing | ✅ | none |
| clean-python-django-view | ✅ | none |
| clean-go-worker-pool | ✅ | none |
| clean-rust-error-handling | ✅ | none |
| clean-csharp-repository-pattern | ✅ | none |
| clean-sec-parameterized-queries | ✅ | none |
| clean-sec-bcrypt-auth | ✅ | none |
| clean-sec-input-validation | ✅ | none |
| clean-sec-csrf-protection | ✅ | none |
| clean-sec-jwt-proper | ✅ | none |
| clean-sec-python-secure-api | ✅ | none |
| clean-sec-go-secure-handler | ✅ | none |
| clean-sec-rust-safe-crypto | ✅ | none |
| clean-sec-java-prepared-stmt | ✅ | none |
| clean-sec-csharp-ef-core | ✅ | none |
| clean-sec-ruby-strong-params | ✅ | none |
| clean-sec-php-pdo-prepared | ✅ | none |
| clean-sec-python-defusedxml | ✅ | none |
| clean-sec-go-template-safe | ✅ | none |
| clean-sec-kotlin-secure-app | ✅ | none |
| clean-sec-csharp-anti-forgery | ✅ | none |
| clean-sec-python-safe-redirect | ✅ | none |
| clean-sec-swift-secure-networking | ✅ | none |
| clean-sec-rust-safe-parsing | ✅ | none |
| clean-sec-python-crypto-proper | ✅ | none |
| clean-sec-java-spring-security | ✅ | none |
| clean-sec-go-rate-limited-api | ✅ | none |
| clean-sec-php-password-hash | ✅ | none |
| clean-sec-sanitized-template | ✅ | none |
| clean-sec-yaml-safe-load | ✅ | none |
| clean-err-proper-error-handling | ✅ | none |
| clean-db-transaction-pattern | ✅ | none |
| clean-conc-bounded-parallel | ✅ | none |
| clean-perf-efficient-lookup | ✅ | none |
| clean-obs-structured-logging | ✅ | none |
| clean-maint-named-constants | ✅ | none |
| clean-test-isolated-tests | ✅ | none |
| clean-go-proper-errors | ✅ | none |
| clean-python-proper-exceptions | ✅ | none |
| clean-doc-well-documented-api | ✅ | none |
| clean-cicd-secure-workflow | ✅ | none |
| clean-struct-modular-service | ✅ | none |
| clean-well-structured-modules-py | ✅ | none |
| clean-proper-concurrency-ts | ✅ | none |
| clean-go-idiomatic-errors | ✅ | none |
| clean-rust-result-handling | ✅ | none |
| clean-kotlin-null-safety | ✅ | none |
| clean-swift-optional-binding | ✅ | none |
| clean-java-try-with-resources | ✅ | none |
| clean-php-prepared-statements | ✅ | none |
| clean-ruby-safe-sinatra | ✅ | none |
| clean-python-proper-logging | ✅ | none |
| clean-csharp-parameterized | ✅ | none |
| clean-cpp-smart-pointers | ✅ | none |
| lang-clean-rust-error-handling | ✅ | none |
| lang-clean-kotlin-coroutines | ✅ | none |
| lang-clean-swift-optionals | ✅ | none |
| lang-clean-ruby-service | ✅ | none |
| clean-iac-terraform-secure | ✅ | none |
| clean-iac-dockerfile-hardened | ✅ | none |
| clean-iac-k8s-secure-pod | ✅ | none |
| clean-cfg-validated-config | ✅ | none |
| clean-rate-express-limits | ✅ | none |
| clean-rel-retry-circuit | ✅ | none |
| clean-cache-with-ttl | ✅ | none |
| clean-scale-redis-session | ✅ | none |
| clean-cloud-aws-iam-least-priv | ✅ | none |
| clean-k8s-secure-deployment | ✅ | none |
| clean-dockerfile-multi-stage | ✅ | none |
| clean-cicd-secure-pipeline | ✅ | none |
| clean-terraform-azure-secure | ✅ | none |
| clean-cfg-vault-secrets | ✅ | none |
| clean-rel-graceful-shutdown | ✅ | none |
| clean-rate-graphql-depth | ✅ | none |
| clean-cost-tagged-resources | ✅ | none |
| clean-scale-distributed-workers | ✅ | none |
| clean-cache-stampede-prevention | ✅ | none |
| clean-cloud-gcp-secure | ✅ | none |
| clean-rel-deadletter-queue | ✅ | none |
| clean-comp-gdpr-compliant-api | ✅ | none |
| clean-comp-pci-tokenized | ✅ | none |
| clean-comp-audit-trail | ✅ | none |
| clean-a11y-accessible-form | ✅ | none |
| clean-i18n-proper-localization | ✅ | none |
| clean-ethics-fair-pricing | ✅ | none |
| clean-ux-consistent-errors | ✅ | none |
| clean-compat-versioned-api | ✅ | none |
| clean-deps-well-maintained | ✅ | none |
| clean-porta-cross-platform-paths | ✅ | none |
| clean-a11y-accessible-dropdown | ✅ | none |
| clean-sov-region-aware-storage | ✅ | none |
| clean-comp-data-retention | ✅ | none |
| clean-a11y-video-accessible | ✅ | none |
| clean-i18n-rtl-support | ✅ | none |
| clean-ethics-transparent-algo | ✅ | none |
| clean-compat-graceful-deprecation | ✅ | none |
| clean-porta-cross-platform-scripts | ✅ | none |
| clean-ux-proper-loading-states | ✅ | none |
| clean-hallu-proper-go | ✅ | none |
| clean-aics-proper-file-upload | ✅ | none |
| clean-fw-proper-django | ✅ | none |
| clean-swdev-early-return | ✅ | none |
| clean-agent-content-filter | ✅ | none |
| clean-agent-sandboxed-tools | ✅ | none |
| clean-hallu-proper-api-usage | ✅ | none |
| clean-aics-proper-auth | ✅ | none |
| clean-fw-secure-express | ✅ | none |
| clean-swdev-clean-architecture | ✅ | none |
| clean-agent-rag-with-guards | ✅ | none |
| clean-aics-proper-model-serving | ✅ | none |
| clean-aics-proper-vector-store | ✅ | none |
| clean-hallu-proper-react | ✅ | none |
| clean-well-documented-library-ts | ❌ | DOC-900 |
| clean-proper-api-design-ts | ✅ | none |
| clean-structured-logging-py | ✅ | none |
| clean-proper-error-handling-go | ✅ | none |
| clean-concurrent-go-mutex | ✅ | none |
| clean-well-tested-module-ts | ✅ | none |
| clean-portable-path-handling-ts | ✅ | none |
| clean-rate-limited-server-ts | ✅ | none |
| clean-privacy-aware-logging-ts | ✅ | none |
| clean-database-with-pool-and-index-py | ✅ | none |
| clean-terraform-well-structured-hcl | ✅ | none |
| clean-docker-multi-stage-dockerfile | ✅ | none |
| clean-github-actions-secure-yaml | ✅ | none |
| clean-data-sovereignty-compliant-ts | ✅ | none |
| clean-agent-guardrails-ts | ✅ | none |
| clean-well-tested-utility-ts | ❌ | DOC-900 |
| clean-robust-error-handling-ts | ✅ | none |
| clean-accessible-form-tsx | ✅ | none |
| clean-i18n-proper-formatting-ts | ✅ | none |
| supply-lockfile-integrity-check-ts | ✅ | none |
| clean-concurrent-worker-pool-ts | ✅ | none |
| clean-secure-api-middleware-ts | ✅ | none |
| clean-db-migration-py | ✅ | none |
| clean-logging-best-practices-ts | ✅ | none |
| clean-graceful-shutdown-ts | ✅ | none |
| clean-input-validation-zod-ts | ✅ | none |
| adv-clean-rate-limited-api-ts | ✅ | none |
| adv-clean-parameterized-query-ts | ✅ | none |
| adv-clean-env-validation-ts | ✅ | none |
| adv-clean-secure-upload-ts | ✅ | none |
| adv-clean-structured-error-handler-ts | ✅ | none |

**Clean code FP rate: 2/191 cases had false positives (1.0%)**

## Failed Cases

| Case | Difficulty | Category | Missed Rules | False Positives |
|------|------------|----------|--------------|-----------------|
| cost-wasteful-resources | medium | cost-effectiveness | COST-001 | — |
| i18n-hardcoded-strings | easy | internationalization | I18N-001 | — |
| python-biased-model | medium | ethics-bias | ETHICS-001 | — |
| python-ai-deprecated-api | medium | ai-code-safety | FW-001 | — |
| cicd-insecure-workflow | medium | ci-cd | CICD-001 | — |
| conc-ts-async-race | hard | concurrency | CONC-001 | — |
| sec-deep-ssrf-java-url | medium | security | SEC-001 | — |
| sec-deep-nosql-deleteMany | medium | injection | SEC-001 | — |
| sec-deep-deserial-csharp-binary | medium | security | SEC-001 | — |
| sec-deep-xxe-python-etree | medium | security | SEC-001 | — |
| sec-deep-cors-wildcard-creds | easy | security | SEC-001 | — |
| sec-deep-static-iv | hard | security | SEC-001 | — |
| sec-deep-sqli-ruby-interpolation | easy | injection | SEC-001 | — |
| sec-deep-cmdi-python-subprocess | easy | injection | SEC-001 | — |
| sec-deep-xss-go-fprintf | easy | xss | SEC-001 | — |
| err-deep-process-exit | medium | error-handling | ERR-001 | — |
| conc-deep-missing-await | medium | concurrency | CONC-001 | — |
| obs-no-trace-spans-java | medium | observability | OBS-001 | — |
| doc-outdated-readme-example-py | medium | documentation | DOC-001 | — |
| cicd-no-test-stage-yaml | easy | ci-cd | CICD-001 | — |
| cicd-hardcoded-creds-in-pipeline-yaml | easy | ci-cd | CICD-001 | — |
| lang-go-fmt-errorf-no-wrap | medium | error-handling | ERR-001 | — |
| lang-ruby-open-uri | medium | security | SEC-001 | — |
| lang-csharp-insecure-deserialization | medium | security | SEC-001 | — |
| lang-csharp-controller-no-auth | medium | auth | AUTH-001 | — |
| lang-java-thread-unsafe-singleton | medium | concurrency | CONC-001 | — |
| lang-python-assert-validation | medium | error-handling | ERR-001 | — |
| lang-cpp-buffer-overflow | easy | security | SEC-001 | — |
| lang-cpp-use-after-free | hard | security | SEC-001 | — |
| lang-swift-force-unwrap-chain | easy | error-handling | ERR-001 | — |
| lang-elixir-atom-leak | hard | security | SEC-001 | — |
| lang-lua-global-pollution | medium | security | SEC-001 | — |
| cfg-deep-env-no-validation | easy | configuration | CFG-001 | — |
| iac-deep-terraform-no-logging | medium | iac-security | IAC-001 | — |
| iac-deep-terraform-unencrypted-ebs | easy | iac-security | IAC-001 | — |
| cicd-deep-self-hosted-runner-risk | hard | cicd | CICD-001 | — |
| cloud-deep-gcp-default-network | medium | cloud | CLOUD-001 | — |
| cloud-deep-aws-rds-no-ssl | hard | cloud | CLOUD-001 | — |
| cloud-deep-aws-lambda-vpc-no-nat | hard | cloud | CLOUD-001 | — |
| cost-deep-no-resource-tags | easy | cost-effectiveness | COST-001 | — |
| cost-deep-over-provisioned-instance | medium | cost-effectiveness | COST-001 | — |
| scale-deep-global-singleton-state | hard | scalability | SCALE-001 | — |
| rate-deep-graphql-no-depth | hard | rate-limiting | RATE-001 | — |
| rate-deep-websocket-no-limit | medium | rate-limiting | RATE-001 | — |
| comp-deep-minor-data-no-coppa | hard | compliance | COMP-001 | — |
| ethics-deep-discriminatory-pricing | easy | ethics | ETHICS-001 | — |
| ethics-deep-addictive-mechanics | hard | ethics | ETHICS-001 | — |
| i18n-deep-date-format-hardcoded | medium | internationalization | I18N-001 | — |
| i18n-deep-string-concat-plurals | medium | internationalization | I18N-001 | — |
| i18n-deep-regex-ascii-only | medium | internationalization | I18N-001 | — |
| comp-deep-right-to-erasure-missing | hard | compliance | COMP-001 | — |
| comp-deep-biometric-no-consent | hard | compliance | COMP-001 | — |
| sov-deep-cdn-no-geo-restriction | hard | sovereignty | SOV-001 | — |
| ethics-deep-shadow-banning | hard | ethics | ETHICS-001 | — |
| ethics-deep-algorithmic-bias-hiring | hard | ethics | ETHICS-001 | — |
| deps-deep-typosquat-risk | easy | dependency-health | DEPS-001 | — |
| i18n-deep-locale-dependent-sorting | hard | internationalization | I18N-001 | — |
| hallu-deep-wrong-config-options | medium | hallucination | HALLU-001 | — |
| hallu-deep-invented-css-properties | medium | hallucination | HALLU-001 | — |
| hallu-deep-python-nonexistent-imports | easy | hallucination | HALLU-001 | — |
| hallu-deep-promise-methods | medium | hallucination | HALLU-001 | — |
| hallu-deep-typescript-fake-utility-types | hard | hallucination | HALLU-001 | — |
| hallu-deep-rust-fake-traits | hard | hallucination | HALLU-001 | — |
| hallu-deep-java-stream-api | medium | hallucination | HALLU-001 | — |
| hallu-deep-csharp-fake-linq | medium | hallucination | HALLU-001 | — |
| hallu-deep-terraform-fake-resources | hard | hallucination | HALLU-001 | — |
| hallu-deep-webpack-fake-plugins | medium | hallucination | HALLU-001 | — |
| hallu-deep-prisma-fake-methods | medium | hallucination | HALLU-001 | — |
| hallu-deep-env-var-nonexistent | easy | hallucination | HALLU-001 | — |
| hallu-deep-sql-fake-functions | medium | hallucination | HALLU-001 | — |
| hallu-deep-node-fake-modules | medium | hallucination | HALLU-001 | — |
| hallu-deep-aws-sdk-fake-calls | medium | hallucination | HALLU-001 | — |
| hallu-deep-github-api-fake | hard | hallucination | HALLU-001 | — |
| hallu-crypto-hash-method | medium | hallucination-detection | HALLU-001 | — |
| hallu-js-string-contains | easy | hallucination-detection | HALLU-001 | — |
| hallu-python-os-makedirs-exist | medium | hallucination-detection | HALLU-001 | — |
| hallu-rust-phantom-crate | hard | hallucination-detection | HALLU-001 | — |
| hallu-python-requests-async | medium | hallucination-detection | HALLU-001 | — |
| hallu-java-list-stream-toArray | hard | hallucination-detection | HALLU-001 | — |
| hallu-python-json-loads-file | easy | hallucination-detection | HALLU-001 | — |
| struct-deeply-nested-conditionals-py | easy | code-structure | STRUCT-001 | — |
| struct-long-parameter-list-go | easy | code-structure | STRUCT-001 | — |
| agent-unrestricted-tool-access-ts | medium | agent-instructions | AGENT-001 | — |
| agent-system-prompt-injection-py | hard | agent-instructions | AGENT-001 | — |
| ethics-age-filtering-ts | medium | ethics-bias | ETHICS-001 | — |
| ethics-biased-training-data-py | hard | ethics-bias | ETHICS-001 | — |
| ethics-location-pricing-js | medium | ethics-bias | ETHICS-001 | — |
| cicd-secrets-in-workflow-yaml | easy | ci-cd | CICD-001 | — |
| cicd-no-pinned-actions-yaml | medium | ci-cd | CICD-001 | — |
| compat-removed-method-signature-ts | medium | backwards-compatibility | COMPAT-001 | — |
| compat-dropped-optional-param-java | easy | backwards-compatibility | COMPAT-001 | — |
| doc-missing-module-docs-py | easy | documentation | DOC-001 | — |
| doc-complex-config-no-docs-ts | medium | documentation | DOC-001 | — |
| doc-undocumented-go-package | easy | documentation | DOC-001 | — |
| api-inconsistent-error-responses-py | medium | api-design | API-001 | — |
| swdev-no-gitignore-sensitive-py | easy | software-practices | SWDEV-001 | — |
| porta-os-specific-commands-py | easy | portability | PORTA-001 | — |
| porta-registry-access-csharp | medium | portability | PORTA-001 | — |
| cache-repeated-db-queries-ts | easy | caching | CACHE-001 | — |
| cfg-scattered-env-no-validation-ts | easy | configuration | CFG-001 | — |
| cost-oversized-lambda-py | easy | cost-effectiveness | COST-001 | — |
| clean-well-documented-library-ts | easy | clean | — | DOC-900 |
| hallu-python-typing-protocol | medium | hallucination-detection | HALLU-001 | — |
| hallu-fetch-abort-method | easy | hallucination-detection | HALLU-001 | — |
| struct-circular-dependency-ts | medium | code-structure | STRUCT-001 | — |
| doc-no-api-changelog-ts | medium | documentation | DOC-001 | — |
| cloud-singleton-state-ts | medium | cloud-readiness | CLOUD-001 | — |
| data-graphql-introspection-ts | hard | data-security | DATA-001 | — |
| obs-lost-error-context-ts | medium | observability | OBS-001 | — |
| cfg-secrets-in-config-file-json | easy | configuration | CFG-001 | — |
| i18n-hardcoded-currency-ts | easy | internationalization | I18N-001 | — |
| ux-confusing-error-messages-ts | easy | user-experience | UX-001 | — |
| supply-typosquatting-risk-json | medium | supply-chain | DEPS-001 | — |
| conc-async-generator-deadlock-py | hard | concurrency | CONC-001 | — |
| cost-no-resource-cleanup-py | hard | cost-effectiveness | COST-001 | — |
| porta-os-specific-path-sep-ts | easy | portability | PORTA-001 | — |
| hallu-node-crypto-sign-method | medium | hallucination-detection | HALLU-001 | — |
| hallu-java-stream-filterMap | medium | hallucination-detection | HALLU-001 | — |
| i18n-string-length-validation-ts | hard | internationalization | I18N-001 | — |
| comp-no-license-header-ts | easy | compliance | COMP-001 | — |
| clean-well-tested-utility-ts | medium | clean | — | DOC-900 |
| doc-jsdoc-param-mismatch-ts | easy | documentation | DOC-001 | — |
| db-concurrent-counter-no-lock-py | medium | database | DB-001 | — |
| hallu-go-generics-constraint-go | hard | hallucination-detection | HALLU-001 | — |
| hallu-css-parent-selector | easy | hallucination-detection | HALLU-001 | — |
| cfg-env-not-validated-ts | easy | configuration | CFG-001 | — |
| adv-iac-s3-no-versioning-hcl | easy | iac-security | IAC-001 | — |

---

*Generated by [Judges Panel](https://github.com/KevinRabun/judges) benchmark suite.*
