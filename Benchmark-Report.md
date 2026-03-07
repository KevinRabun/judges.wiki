# Judges Panel — Benchmark Report

> Auto-generated on 2026-03-07T23:03:38.247Z · v3.23.16

| Metric | Value |
|--------|-------|
| Overall Grade | 🟢 **A** |
| Test Cases | 301 |
| Detection Rate | 91.7% (276/301) |
| Precision (lenient) | 100.0% |
| Recall (lenient) | 82.6% |
| F1 Score (lenient) | 90.4% |
| Precision (strict) | 100.0% |
| Recall (strict) | 64.4% |
| F1 Score (strict) | 78.4% |
| True Positives | 355 (strict: 277) |
| False Negatives | 75 (strict: 153) |
| False Positives | 0 |

## False Positive Rate

**Overall FP Rate: 0.0%**

The false positive rate measures how often the tool flags code that is actually correct.
Lower is better. Industry-standard SAST tools typically range from 20-60% FP rates.

## Detection by Difficulty

| Difficulty | Detected | Total | Rate |
|------------|----------|-------|------|
| easy | 94 | 96 | 97.9% |
| medium | 125 | 144 | 86.8% |
| hard | 57 | 61 | 93.4% |

## Results by Category

| Category | Detected | Total | Precision | Recall | F1 | FP Rate |
|----------|----------|-------|-----------|--------|-----|---------|
| accessibility | 3 | 3 | 100.0% | 100.0% | 100.0% | 0.0% |
| agent-instructions | 1 | 2 | 100.0% | 33.3% | 50.0% | 0.0% |
| ai-code-safety | 3 | 5 | 100.0% | 57.1% | 72.7% | 0.0% |
| api-design | 3 | 4 | 100.0% | 75.0% | 85.7% | 0.0% |
| auth | 17 | 17 | 100.0% | 100.0% | 100.0% | 0.0% |
| authentication | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| backwards-compatibility | 3 | 3 | 100.0% | 100.0% | 100.0% | 0.0% |
| caching | 2 | 3 | 100.0% | 40.0% | 57.1% | 0.0% |
| ci-cd | 2 | 3 | 100.0% | 60.0% | 75.0% | 0.0% |
| clean | 53 | 53 | 100.0% | 100.0% | 100.0% | 0.0% |
| cloud-readiness | 3 | 4 | 100.0% | 75.0% | 85.7% | 0.0% |
| code-structure | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| compliance | 3 | 3 | 100.0% | 100.0% | 100.0% | 0.0% |
| concurrency | 4 | 8 | 100.0% | 44.4% | 61.5% | 0.0% |
| configuration | 4 | 4 | 100.0% | 57.1% | 72.7% | 0.0% |
| cost | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| cost-effectiveness | 0 | 2 | 100.0% | 0.0% | 0.0% | 0.0% |
| data-security | 4 | 5 | 100.0% | 72.7% | 84.2% | 0.0% |
| data-sovereignty | 2 | 2 | 100.0% | 66.7% | 80.0% | 0.0% |
| database | 2 | 3 | 100.0% | 50.0% | 66.7% | 0.0% |
| dependencies | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| dependency-health | 2 | 2 | 100.0% | 66.7% | 80.0% | 0.0% |
| documentation | 2 | 3 | 100.0% | 66.7% | 80.0% | 0.0% |
| error-handling | 9 | 9 | 100.0% | 100.0% | 100.0% | 0.0% |
| ethics-bias | 1 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| framework-safety | 2 | 2 | 100.0% | 50.0% | 66.7% | 0.0% |
| i18n | 1 | 1 | 100.0% | 100.0% | 100.0% | 0.0% |
| iac | 4 | 4 | 100.0% | 66.7% | 80.0% | 0.0% |
| iac-security | 7 | 7 | 100.0% | 50.0% | 66.7% | 0.0% |
| injection | 48 | 48 | 100.0% | 98.0% | 99.0% | 0.0% |
| internationalization | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| logging-privacy | 3 | 3 | 100.0% | 83.3% | 90.9% | 0.0% |
| maintainability | 2 | 4 | 100.0% | 40.0% | 57.1% | 0.0% |
| observability | 3 | 3 | 100.0% | 75.0% | 85.7% | 0.0% |
| performance | 8 | 8 | 100.0% | 90.9% | 95.2% | 0.0% |
| portability | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| rate-limiting | 2 | 3 | 100.0% | 50.0% | 66.7% | 0.0% |
| reliability | 5 | 5 | 100.0% | 100.0% | 100.0% | 0.0% |
| scalability | 2 | 4 | 100.0% | 28.6% | 44.4% | 0.0% |
| security | 44 | 45 | 100.0% | 88.0% | 93.6% | 0.0% |
| software-practices | 1 | 2 | 100.0% | 33.3% | 50.0% | 0.0% |
| testing | 3 | 4 | 100.0% | 60.0% | 75.0% | 0.0% |
| ux | 2 | 2 | 100.0% | 100.0% | 100.0% | 0.0% |
| xss | 7 | 7 | 100.0% | 100.0% | 100.0% | 0.0% |

## Results by Judge

| Judge | Findings | TP | FP | Precision | FP Rate |
|-------|----------|-----|-----|-----------|---------|
| A11Y | 12 | 10 | 1 | 90.9% | 9.1% |
| AGENT | 2 | 2 | 0 | 100.0% | 0.0% |
| AICS | 30 | 7 | 0 | 100.0% | 0.0% |
| API | 52 | 6 | 1 | 85.7% | 14.3% |
| AUTH | 37 | 23 | 1 | 95.8% | 4.2% |
| CACHE | 3 | 2 | 0 | 100.0% | 0.0% |
| CFG | 6 | 3 | 0 | 100.0% | 0.0% |
| CICD | 9 | 1 | 0 | 100.0% | 0.0% |
| CLOUD | 14 | 3 | 0 | 100.0% | 0.0% |
| COMP | 25 | 7 | 1 | 87.5% | 12.5% |
| COMPAT | 10 | 3 | 0 | 100.0% | 0.0% |
| CONC | 22 | 5 | 0 | 100.0% | 0.0% |
| COST | 19 | 1 | 0 | 100.0% | 0.0% |
| CYBER | 172 | 119 | 1 | 99.2% | 0.8% |
| DATA | 74 | 19 | 1 | 95.0% | 5.0% |
| DB | 29 | 4 | 1 | 80.0% | 20.0% |
| DEPS | 11 | 6 | 2 | 75.0% | 25.0% |
| DOC | 57 | 2 | 21 | 8.7% | 91.3% |
| ERR | 50 | 9 | 3 | 75.0% | 25.0% |
| ETHICS | 3 | 1 | 0 | 100.0% | 0.0% |
| FW | 9 | 1 | 0 | 100.0% | 0.0% |
| I18N | 15 | 8 | 1 | 88.9% | 11.1% |
| IAC | 21 | 20 | 1 | 95.2% | 4.8% |
| LOGPRIV | 19 | 12 | 1 | 92.3% | 7.7% |
| MAINT | 6 | 1 | 0 | 100.0% | 0.0% |
| OBS | 89 | 3 | 3 | 50.0% | 50.0% |
| PERF | 37 | 11 | 0 | 100.0% | 0.0% |
| PORTA | 21 | 3 | 0 | 100.0% | 0.0% |
| RATE | 16 | 1 | 0 | 100.0% | 0.0% |
| REL | 49 | 5 | 1 | 83.3% | 16.7% |
| SCALE | 45 | 1 | 0 | 100.0% | 0.0% |
| SEC | 193 | 87 | 0 | 100.0% | 0.0% |
| SOV | 5 | 2 | 0 | 100.0% | 0.0% |
| STRUCT | 1 | 1 | 0 | 100.0% | 0.0% |
| SWDEV | 3 | 1 | 0 | 100.0% | 0.0% |
| TEST | 9 | 3 | 1 | 75.0% | 25.0% |
| UX | 15 | 2 | 0 | 100.0% | 0.0% |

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

**Clean code FP rate: 0/53 cases had false positives (0.0%)**

## Failed Cases

| Case | Difficulty | Category | Missed Rules | False Positives |
|------|------------|----------|--------------|-----------------|
| scale-global-state | medium | scalability | SCALE-001 | — |
| maint-god-function | medium | maintainability | MAINT-001 | — |
| cost-wasteful-resources | medium | cost-effectiveness | COST-001 | — |
| cache-no-caching | medium | caching | CACHE-001 | — |
| swift-keychain-misuse | medium | data-security | DATA-001, SEC-001, AUTH-001 | — |
| python-n-plus-1 | medium | scalability | PERF-001, SCALE-001, DB-001 | — |
| ts-untestable-globals | medium | testing | TEST-001, STRUCT-001 | — |
| python-biased-model | medium | ethics-bias | ETHICS-001 | — |
| ts-inefficient-api-calls | medium | cost-effectiveness | COST-001, PERF-001 | — |
| ts-local-filesystem-state | medium | cloud-readiness | CLOUD-001 | — |
| ts-agent-excessive-perms | medium | agent-instructions | AGENT-001, AICS-001 | — |
| ts-ai-hallucinated-api | medium | ai-code-safety | AICS-001 | — |
| python-ai-deprecated-api | medium | ai-code-safety | AICS-001, DEPS-001 | — |
| ts-code-smells | easy | software-practices | STRUCT-001, DOC-001 | — |
| conc-go-race-condition | medium | concurrency | CONC-001 | — |
| conc-python-shared-mutable-default | medium | concurrency | CONC-001 | — |
| conc-java-unsynchronized-singleton | hard | concurrency | CONC-001 | — |
| db-connection-leak | medium | database | DB-001, DATA-001 | — |
| doc-no-docs-public-api | easy | documentation | DOC-001 | — |
| cicd-insecure-workflow | medium | ci-cd | CICD-001 | — |
| rate-no-rate-limiting-auth | medium | rate-limiting | RATE-001 | — |
| maint-god-function | medium | maintainability | MAINT-001 | — |
| sec-regex-dos | hard | security | PERF-001 | — |
| conc-ts-async-race | hard | concurrency | CONC-001 | — |
| api-graphql-no-depth-limit | hard | api-design | API-001 | — |

---

*Generated by [Judges Panel](https://github.com/KevinRabun/judges) benchmark suite.*
