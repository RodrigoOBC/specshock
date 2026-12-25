# SpecShock — Product Requirements Document (MVP v0.1)

> **Your API changed. Know what to test.**

**Status:** initial product specification for review and incremental implementation. No implementation or release is implied by this document.

## 1. Problem statement

Developers and quality engineers receive OpenAPI changes in pull requests but still have to translate technical differences into concrete regression scenarios. A removed operation, a newly mandatory request field, or a removed enum value may break a caller, yet reading a specification diff does not by itself establish what to verify.

Teams need a repeatable, locally runnable way to turn supported contract changes into an evidence-based test checklist before merging. The tool should be useful without requiring an LLM, a paid account, or access to a running API.

## 2. Solution and product positioning

SpecShock is a CLI for comparing a baseline and a candidate OpenAPI document and generating test recommendations associated with the detected changes. It is intended for open-source distribution and use in existing repositories, both locally and in CI. Its distinguishing goal is **change-to-test traceability**, not becoming a comprehensive OpenAPI compatibility engine or claiming to generate complete coverage.

Primary users:
- QA / test automation engineers planning regression tests;
- API developers reviewing contract changes;
- reviewers and CI maintainers who want a repeatable gate with actionable evidence.

The first release accepts local JSON or YAML OpenAPI 3.0.x documents, detects three deliberately bounded change categories, and presents the affected operation, location, old/new evidence, potential impact and suggested verification scenarios. A development-only demonstration can use two synthetic API specs; no live service is required.

Existing tools such as [oasdiff](https://github.com/oasdiff/oasdiff) already specialize in contract comparison. SpecShock should focus its initial scope on useful test guidance; evaluate a library or adapter before attempting broad diff functionality from scratch.

## 3. Goals and non-goals

| ID | Goal | Evidence of success |
| --- | --- | --- |
| G1 | Make meaningful API changes visible | All three supported categories are detected in synthetic fixtures; unchanged controls produce no false finding for these categories. |
| G2 | Turn changes into actionable verification | Every finding references the operation and exact change, with at least one scenario and an explicit verification condition. |
| G3 | Work naturally in existing repositories | A clean checkout can install dependencies with pnpm, run the CLI on fixtures, and generate a reproducible Markdown report. |
| G4 | Allow optional CI enforcement | CI can distinguish successful analysis, supported potentially breaking changes, and failed/incomplete analysis via exit codes. |
| G5 | Protect trust and data | No network requests, credentials, paid APIs, or fabricated expected response codes; limitations and incomplete analysis are visible. |

Adoption target (not a forecast): enable a new user to understand the value from a single command and a small demo in a few minutes. Measure actual adoption only after distribution is authorized and available.

## 4. User stories

1. **US-01:** As a developer, I want to provide the previous and proposed API specifications so that I can see what changed before merging.
2. **US-02:** As a QA engineer, I want to detect a removed HTTP operation so that I can review affected consumers and regression tests.
3. **US-03:** As a QA engineer, I want to detect a request property that became required so that I can verify valid and missing-field cases.
4. **US-04:** As a QA engineer, I want to detect request enum values that were removed so that I can verify affected payloads and retained values.
5. **US-05:** As a developer, I want to use local JSON and YAML files interchangeably so that I can compare documents from different toolchains.
6. **US-06:** As a reviewer, I want the finding to include method, path, field, and before/after evidence so that I can trace the recommendation to the contract.
7. **US-07:** As a QA engineer, I want precise test suggestions that do not invent business rules or status codes so that I can review them before execution.
8. **US-08:** As a CI maintainer, I want a Markdown report so that I can store it as a build artifact or display it in a pull request.
9. **US-09:** As a CI maintainer, I want an optional failure policy for detected potentially breaking changes so that I can apply my team's review rules.
10. **US-10:** As a CLI user, I want clear diagnostics when an input is invalid or an unsupported relevant structure cannot be analyzed so that I do not mistake incomplete analysis for compatibility.
11. **US-11:** As a security-conscious developer, I want all comparison and scenario generation to happen locally without credentials or API calls.
12. **US-12:** As an open-source adopter, I want reproducible usage instructions, synthetic examples and a CI integration example so that I can try SpecShock without changing my production service.

## 5. Implementation decisions

### 5.1 Domain vocabulary and scope

- **Baseline:** the older OpenAPI document. **Candidate:** the proposed newer document. Comparisons are directional.
- **Operation:** one HTTP method at one exact path template; do not identify operations solely by operationId or schema name.
- **Finding:** a supported, observed difference with a stable rule identifier, operation key, location, and minimal before/after evidence. A potentially breaking finding describes risk to existing consumers, not proof that production is broken.
- **Scenario:** a suggested human-reviewable verification of the change, linked to its finding. It is not an executed, generated-code, or passing test.
- **Supported comparison:** a comparison of the documented rule set only. A clean result must never be described as proof of full compatibility.

### 5.2 Supported rule set

| Rule ID | Detect when | Minimum scenario guidance | Negative control |
| --- | --- | --- | --- |
| R-001 | An operation present in baseline is absent in candidate (including when its entire path is removed). | Review affected consumers and verify migration/removal according to the candidate contract; do not infer HTTP 404. | Method retained at same path; unrelated metadata/reordering. |
| R-002 | A top-level property of an existing operation's application/json request object is newly added to its candidate required list, including an existing optional property becoming required. | Submit a valid request with the required property; omit that property and check candidate contract rejection/validation. | Required list order changes; property remains optional; response-only required changes. |
| R-003 | A previously allowed enum value is absent from the candidate enum for the same top-level request property, when both enum lists are explicitly present and comparable. | Verify each removed value is no longer accepted according to the candidate contract; verify a retained value if one exists. | Enum reordering/addition; response-only or unrelated schema changes. |

Initial request rules apply to comparable, simple, top-level JSON object request schemas on operations present in both documents. Resolve supported same-document references (including referenced request bodies and component schemas) without fetching files or URLs. Shared request schemas must be considered at each consuming operation, rather than treated as disconnected string changes. Never reinterpret response schemas as request schemas. If a relevant schema cannot be interpreted reliably, report the limitation and fail the comparison rather than invent a result. Other changes (response rules, new media types, parameters, schema composition, nested object comparisons, etc.) are outside the first release's rule set; publish that limitation in every report. Changes outside the rule set must not be labeled safe.

### 5.3 Proposed CLI contract

The initial command is `specshock diff <baseline> <candidate>`. Default output is readable terminal text, deterministic for the same inputs. `--format markdown` outputs a self-contained Markdown report to stdout; operational errors go to stderr. An optional `--fail-on-breaking` converts detected supported potentially breaking findings into a nonzero gate result.

| Exit code | Meaning |
| --- | --- |
| 0 | Comparison completed successfully; without the gate, findings alone do not fail the command. With the gate, no supported potentially breaking finding was detected. |
| 1 | Comparison completed, gate enabled, and at least one supported potentially breaking finding exists. The report is still emitted. |
| 2 | Invalid invocation/input or unsupported relevant content preventing reliable comparison. Never present such a run as a clean, complete result. |

Reports contain an outcome, rule-set scope, finding count, affected method/path, rule ID, location, before/after evidence and scenario recommendations. Use a stable order (operation, rule, location, then value when relevant), avoid duplicates, and keep warnings distinguishable from findings. When no supported finding exists, say so explicitly and retain the scope disclaimer.

### 5.4 Security and maintainability

- Local files only; no calls to API endpoints, AI services or the network, no telemetry, no automatic GitHub comments or writes. Reject external/cross-file references and guard against missing, cyclic, or invalid relevant references; never follow an untrusted specification outside the input documents.
- Parse JSON/YAML with a safe, maintained parser and validate supported structures before use. Treat specification descriptions/examples as untrusted text: never execute them, render active HTML, or embed full payloads/secrets in reports. Include only the minimal evidence required to identify the finding.
- Deterministic, rule-based scenario generation. Reuse a consistent finding model for all reporters; keep parsing, comparison, recommendation and rendering responsibilities separable without unnecessary abstractions.
- **Proposed development stack:** TypeScript, Node.js LTS, pnpm, and a lightweight test runner. Select maintained libraries and exact Node/package versions during the initial implementation ticket. No web app, backend, database or AI provider is needed for the MVP.
- The CLI must remain framework-agnostic. Playwright/ACA integration is a possible later extension, not required to use SpecShock.

## 6. Testing decisions

Use behavior-focused tests, with the main public seam being the actual CLI invocation using synthetic local fixture files. The highest-value check is the generated report and exit status, not the internals of the differ. Supplement it with narrow unit tests for direction-sensitive rule evaluation and reference-resolution edge cases only when useful. There is no existing implementation or prior test suite at project initialization.

| Check | Acceptance evidence |
| --- | --- |
| Positive rules | Independently exercise R-001, R-002 and R-003, including multiple operations and shared schemas; assert rule, method/path, before/after evidence and scenario text. |
| Negative rules | Identical documents; harmless reordered properties, enum additions, metadata edits, response-only changes; no unsupported change may be mistaken for a supported rule. |
| Robust input | Missing files, malformed JSON/YAML, unsupported OpenAPI version, unresolved/cyclic relevant references and external references; return 2 with clear diagnostics. |
| Deterministic reporting | Repeated equivalent comparison returns identical ordered findings; chained shared schemas and removed paths do not duplicate findings. Markdown treats untrusted text safely. |
| CI | Check success without a gate, finding with gate, no findings with gate and invalid analysis. Keep report generation independent of exit 1. |
| End-to-end demo | Run the CLI from a clean checkout or locally packed artifact with synthetic baseline/candidate files, then inspect all expected findings and scenarios. |

Tests accompany every vertical slice. Do not rely on the spec alone to mark test execution as passed. Unit, CLI and CI evidence must be reported accurately; manual review of suggested cases is separate from test generation and execution.

## 7. Out of scope (v0.1)

- Exhaustive OpenAPI compatibility classification, OpenAPI 2.0/3.1/3.2, nested/composed schema inference, external/cross-file references, all request formats and response-level diff rules.
- Live endpoint discovery, HTTP execution, recording credentials, scanning remote APIs and generating real payloads from private data.
- LLM calls, prompt engineering, generating implementation-ready Playwright files, CPOM/ACA enforcement, or autonomous PR review and merge.
- GUI, SaaS dashboard, storage, login, hosted service, telemetry, feedback database and automatic tracker write.
- Publishing to npm or any marketplace without separate owner approval.

## 8. Release readiness and open decisions

- Public distribution requires the owner to choose an open-source license (MIT is a proposed default), approve the package name/namespace, and authorize publication. No license or availability claim is made in this initial PRD.
- Before implementation, confirm the proposed stack, supported OpenAPI version, rule boundaries, and CLI/exit behavior. These are concrete recommendations for a small first release rather than immutable architecture decisions.
- A release candidate is ready for review when every MVP story has evidence, the supported rules and limitations are documented, tests/build pass, and the demo and CI example reproduce on a clean environment.
- After the MVP, prioritize wider rule coverage, machine-readable output, test-suite mapping and optionally ACA/Playwright scenario generation based on real adopter feedback.

## 9. References

- [OpenAPI Specification 3.0.3](https://spec.openapis.org/oas/v3.0.3.html)
- [oasdiff](https://github.com/oasdiff/oasdiff) (related contract-diff tooling)
- Planning methodology adapted from Matt Pocock's [to-spec](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec) and [to-tickets](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets).
