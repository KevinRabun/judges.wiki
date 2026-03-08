# Judges Panel — Benchmark Report

> Auto-generated on 2026-03-08T22:50:23.147Z · v3.23.19

| Metric | Value |
|--------|-------|
| Overall Grade | 🟢 **A** |
| Test Cases | 1003 |
| Detection Rate | 100.0% (1003/1003) |
| Precision (lenient) | 98.0% |
| Recall (lenient) | 85.4% |
| F1 Score (lenient) | 91.3% |
| Precision (strict) | 97.7% |
| Recall (strict) | 71.7% |
| F1 Score (strict) | 82.7% |
| True Positives | 702 (strict: 589) |
| False Negatives | 120 (strict: 233) |
| False Positives | 14 |

## False Positive Rate

**Overall FP Rate: 2.0%**

The false positive rate measures how often the tool flags code that is actually correct.
Lower is better. Industry-standard SAST tools typically range from 20-60% FP rates.

## Detection by Difficulty

| Difficulty | Detected | Total | Rate |
|------------|----------|-------|------|
| easy | 346 | 346 | 100.0% |
| medium | 454 | 454 | 100.0% |
| hard | 203 | 203 | 100.0% |

## Results by Category

| Category | Detected | Total | Precision | Recall | F1 | FP Rate |
|----------|----------|-------|-----------|--------|-----|---------|
| accessibility | 15 | 15 | 100.0% | 93.8% | 96.8% | 0.0% |
| agent-instructions | 8 | 8 | 100.0% | 57.1% | 72.7% | 0.0% |
| agent-security | 13 | 13 | 100.0% | 100.0% | 100.0% | 0.0% |
| ai-code-safety | 17 | 17 | 100.0% | 100.0% | 100.0% | 0.0% |
| ai-security | 2 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| api-design | 9 | 9 | 100.0% | 100.0% | 100.0% | 0.0% |
| auth | 42 | 42 | 100.0% | 87.7% | 93.4% | 0.0% |
| backwards-compatibility | 8 | 8 | 100.0% | 100.0% | 100.0% | 0.0% |
| caching | 11 | 11 | 100.0% | 60.0% | 75.0% | 0.0% |
| ci-cd | 9 | 9 | 100.0% | 66.7% | 80.0% | 0.0% |
| cicd | 6 | 6 | 100.0% | 100.0% | 100.0% | 0.0% |
| clean | 189 | 189 | 50.0% | 100.0% | 66.7% | 50.0% |
| cloud | 6 | 6 | 100.0% | 50.0% | 66.7% | 0.0% |
| cloud-readiness | 8 | 8 | 100.0% | 80.0% | 88.9% | 0.0% |
| code-quality | 2 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| code-structure | 9 | 9 | 100.0% | 75.0% | 85.7% | 0.0% |
| compatibility | 4 | 4 | 100.0% | 100.0% | 100.0% | 0.0% |
| compliance | 16 | 16 | 100.0% | 100.0% | 100.0% | 0.0% |
| concurrency | 25 | 25 | 100.0% | 91.7% | 95.7% | 0.0% |
| configuration | 14 | 14 | 100.0% | 57.1% | 72.7% | 0.0% |
| cost-effectiveness | 11 | 11 | 100.0% | 50.0% | 66.7% | 0.0% |
| data-security | 12 | 12 | 100.0% | 85.7% | 92.3% | 0.0% |
| data-sovereignty | 8 | 8 | 100.0% | 58.3% | 73.7% | 0.0% |
| database | 16 | 16 | 100.0% | 81.3% | 89.7% | 0.0% |
| dependencies | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| dependency-health | 9 | 9 | 100.0% | 87.5% | 93.3% | 0.0% |
| documentation | 12 | 12 | 100.0% | 100.0% | 100.0% | 0.0% |
| error-handling | 33 | 33 | 100.0% | 100.0% | 100.0% | 0.0% |
| ethics | 8 | 8 | 100.0% | 100.0% | 100.0% | 0.0% |
| ethics-bias | 8 | 8 | 100.0% | 100.0% | 100.0% | 0.0% |
| framework-safety | 11 | 11 | 100.0% | 66.7% | 80.0% | 0.0% |
| framework-security | 2 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| hallucination | 32 | 32 | 100.0% | 100.0% | 100.0% | 0.0% |
| hallucination-detection | 20 | 20 | 100.0% | 100.0% | 100.0% | 0.0% |
| iac-security | 35 | 35 | 100.0% | 68.1% | 81.0% | 0.0% |
| injection | 68 | 68 | 100.0% | 93.9% | 96.9% | 0.0% |
| internationalization | 13 | 13 | 100.0% | 87.5% | 93.3% | 0.0% |
| logging-privacy | 11 | 11 | 100.0% | 76.5% | 86.7% | 0.0% |
| maintainability | 10 | 10 | 100.0% | 83.3% | 90.9% | 0.0% |
| observability | 11 | 11 | 100.0% | 72.7% | 84.2% | 0.0% |
| performance | 24 | 24 | 100.0% | 95.7% | 97.8% | 0.0% |
| portability | 12 | 12 | 100.0% | 90.0% | 94.7% | 0.0% |
| rate-limiting | 12 | 12 | 100.0% | 71.4% | 83.3% | 0.0% |
| reliability | 15 | 15 | 100.0% | 86.7% | 92.9% | 0.0% |
| scalability | 14 | 14 | 100.0% | 57.1% | 72.7% | 0.0% |
| security | 125 | 125 | 100.0% | 85.9% | 92.4% | 0.0% |
| software-development | 7 | 7 | 100.0% | 100.0% | 100.0% | 0.0% |
| software-practices | 9 | 9 | 100.0% | 66.7% | 80.0% | 0.0% |
| sovereignty | 4 | 4 | 100.0% | 100.0% | 100.0% | 0.0% |
| structure | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| supply-chain | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| testing | 14 | 14 | 100.0% | 100.0% | 100.0% | 0.0% |
| user-experience | 2 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| ux | 7 | 7 | 100.0% | 100.0% | 100.0% | 0.0% |
| xss | 11 | 11 | 100.0% | 94.4% | 97.1% | 0.0% |

## Results by Judge

| Judge | Findings | TP | FP | Precision | FP Rate |
|-------|----------|-----|-----|-----------|---------|
| A11Y | 47 | 30 | 12 | 71.4% | 28.6% |
| AGENT | 3 | 3 | 0 | 100.0% | 0.0% |
| AICS | 92 | 14 | 47 | 23.0% | 77.0% |
| API | 134 | 16 | 38 | 29.6% | 70.4% |
| AUTH | 68 | 43 | 5 | 89.6% | 10.4% |
| CACHE | 13 | 7 | 4 | 63.6% | 36.4% |
| CFG | 10 | 3 | 2 | 60.0% | 40.0% |
| CICD | 22 | 3 | 1 | 75.0% | 25.0% |
| CLOUD | 34 | 4 | 7 | 36.4% | 63.6% |
| COMP | 76 | 14 | 24 | 36.8% | 63.2% |
| COMPAT | 22 | 4 | 6 | 40.0% | 60.0% |
| CONC | 69 | 13 | 21 | 38.2% | 61.8% |
| COST | 67 | 2 | 34 | 5.6% | 94.4% |
| CYBER | 391 | 217 | 89 | 70.9% | 29.1% |
| DATA | 158 | 29 | 32 | 47.5% | 52.5% |
| DB | 67 | 19 | 18 | 51.4% | 48.6% |
| DEPS | 24 | 13 | 8 | 61.9% | 38.1% |
| DOC | 20 | 4 | 12 | 25.0% | 75.0% |
| ERR | 122 | 27 | 35 | 43.5% | 56.5% |
| ETHICS | 10 | 6 | 3 | 66.7% | 33.3% |
| FW | 18 | 5 | 2 | 71.4% | 28.6% |
| HALLU | 2 | 2 | 0 | 100.0% | 0.0% |
| I18N | 39 | 17 | 10 | 63.0% | 37.0% |
| IAC | 72 | 55 | 10 | 84.6% | 15.4% |
| LOGPRIV | 41 | 20 | 7 | 74.1% | 25.9% |
| MAINT | 32 | 7 | 14 | 33.3% | 66.7% |
| OBS | 90 | 6 | 22 | 21.4% | 78.6% |
| PERF | 113 | 27 | 42 | 39.1% | 60.9% |
| PORTA | 61 | 14 | 20 | 41.2% | 58.8% |
| RATE | 38 | 4 | 11 | 26.7% | 73.3% |
| REL | 95 | 17 | 26 | 39.5% | 60.5% |
| SCALE | 132 | 4 | 53 | 7.0% | 93.0% |
| SEC | 418 | 149 | 86 | 63.4% | 36.6% |
| SOV | 34 | 9 | 13 | 40.9% | 59.1% |
| STRUCT | 7 | 2 | 3 | 40.0% | 60.0% |
| SWDEV | 21 | 6 | 6 | 50.0% | 50.0% |
| TEST | 43 | 14 | 19 | 42.4% | 57.6% |
| UX | 50 | 6 | 16 | 27.3% | 72.7% |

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
| clean-hallu-proper-react | ✅ | none |
| clean-well-documented-library-ts | ✅ | none |
| clean-proper-api-design-ts | ✅ | API-001, SEC-001 |
| clean-structured-logging-py | ✅ | DATA-001, LOGPRIV-001 |
| clean-proper-error-handling-go | ✅ | none |
| clean-concurrent-go-mutex | ✅ | none |
| clean-well-tested-module-ts | ✅ | none |
| clean-portable-path-handling-ts | ✅ | none |
| clean-rate-limited-server-ts | ✅ | none |
| clean-privacy-aware-logging-ts | ✅ | DATA-001, CYBER-002, LOGPRIV-001 |
| clean-database-with-pool-and-index-py | ✅ | none |
| clean-terraform-well-structured-hcl | ✅ | IAC-001 |
| clean-docker-multi-stage-dockerfile | ✅ | IAC-001 |
| clean-github-actions-secure-yaml | ✅ | none |
| clean-data-sovereignty-compliant-ts | ✅ | none |
| clean-agent-guardrails-ts | ✅ | none |
| clean-well-tested-utility-ts | ✅ | none |
| clean-robust-error-handling-ts | ✅ | none |
| clean-accessible-form-tsx | ✅ | none |
| clean-i18n-proper-formatting-ts | ✅ | I18N-001 |
| supply-lockfile-integrity-check-ts | ✅ | none |
| clean-concurrent-worker-pool-ts | ✅ | none |
| clean-secure-api-middleware-ts | ✅ | ERR-001 |
| clean-db-migration-py | ✅ | none |
| clean-logging-best-practices-ts | ✅ | none |
| clean-graceful-shutdown-ts | ✅ | REL-001 |
| clean-input-validation-zod-ts | ✅ | API-001, ERR-001 |
| adv-clean-rate-limited-api-ts | ✅ | none |
| adv-clean-parameterized-query-ts | ✅ | none |
| adv-clean-env-validation-ts | ✅ | none |
| adv-clean-secure-upload-ts | ✅ | none |
| adv-clean-structured-error-handler-ts | ✅ | none |

**Clean code FP rate: 0/189 cases had false positives (0.0%)**

---

*Generated by [Judges Panel](https://github.com/KevinRabun/judges) benchmark suite.*
