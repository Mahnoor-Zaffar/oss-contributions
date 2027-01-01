<div align="center">

# My merged upstream PR work

A record of the problems I investigated, the changes I shipped, and the outcomes of my merged pull requests in open-source projects.

[![External Merged PRs](https://img.shields.io/badge/External_Merged_PRs-39-2ea44f?style=for-the-badge&logo=github)](https://github.com/pulls?q=is%3Apr%20author%3AMahnoor-Zaffar%20is%3Amerged%20-user%3AMahnoor-Zaffar%20merged%3A2025-12-31..2026-12-30)
![Upstream Repositories](https://img.shields.io/badge/Upstream_Repos-14-0969da?style=for-the-badge&logo=git)
[![legacy2mcp Merged PRs](https://img.shields.io/badge/legacy2mcp_Merged_PRs-8-0969da?style=for-the-badge&logo=github)](https://github.com/OWASP/legacy2mcp/pulls?q=is%3Apr+is%3Amerged+author%3AMahnoor-Zaffar)
[![Featured Case Studies](https://img.shields.io/badge/Featured_Case_Studies-9-f59e0b?style=for-the-badge&logo=readthedocs)](#my-pr-contributions)
![Tests Added](https://img.shields.io/badge/Tests_Added-190%2B-8250df?style=for-the-badge&logo=pytest)
![Evidence](https://img.shields.io/badge/Evidence-Upstream_Verified-brightgreen?style=for-the-badge&logo=checkmarx)

[![GitHub](https://img.shields.io/badge/GitHub-Mahnoor--Zaffar-181717?style=flat-square&logo=github)](https://github.com/Mahnoor-Zaffar)
[![Portfolio](https://img.shields.io/badge/Portfolio-mahnoorzaffar.dev-0ea5e9?style=flat-square&logo=vercel)](https://www.mahnoorzaffar.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mahnoor_Zaffar-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mahnoor-zaffar/)

</div>

> [!NOTE]
> My contribution totals and case studies cover merged PRs I authored. Each case study links to the PRs behind the changes. The repository statistics describe the projects where I contributed and link to their own sources.

**PR record last verified:** 30 December 2026

### Navigate

[My PR contributions](#my-pr-contributions) · [Temporal Rust SDK](#1-temporal-rust-sdk--correct-labelled-heartbeat-metrics) · [VidXP](#2-vidxp--reproducible-indexing-latency-benchmark) · [CodeBloom](#3-codebloom--backend-hardening-and-first-automated-test-suite) · [legacy2mcp integrations](#4-owasp-legacy2mcp--safe-enterprise-integration) · [SOAP WS-Security](#5-owasp-legacy2mcp--soap-ws-security-xml-signature) · [cve-lite-cli](#6-owasp-cve-lite-cli--correct-npm-dependency-identity-and-workspace-classification) · [Java RMI](#7-owasp-legacy2mcp--allowlisted-java-rmi-tools) · [Windows setup](#8-findmygsoc--windows-local-setup) · [CORBA](#9-owasp-legacy2mcp--typed-corba-tools) · [Recent merges](#other-recent-merged-contributions) · [Upstream repository statistics](#upstream-repository-statistics) · [How I work](#how-i-approach-upstream-work)

---

## My PR contributions

From 31 December 2025 through 30 December 2026, I authored **39 pull requests that merged across 14 repositories I don't own**. That is 35 across 13 public repositories, plus 4 in the private LinkedKraft repository, so GitHub search shows 35 if you don't have access to it. [View the merged PRs on GitHub](https://github.com/pulls?q=is%3Apr%20author%3AMahnoor-Zaffar%20is%3Amerged%20-user%3AMahnoor-Zaffar%20merged%3A2025-12-31..2026-12-30). The nine case studies below highlight selected contributions.

| Project | Area | What my PRs changed | Merged PR evidence |
| --- | --- | --- | --- |
| Temporal Rust SDK | Distributed systems · observability | Correct worker-heartbeat metrics for buffered and custom metrics backends | [temporalio/sdk-rust#1593](https://github.com/temporalio/sdk-rust/pull/1593) |
| VidXP | Video intelligence · performance engineering | Reproducible indexing-latency benchmark with real and synthetic media | [grayhatdevelopers/vidxp#128](https://github.com/grayhatdevelopers/vidxp/pull/128) |
| CodeBloom | Backend engineering · security · testing | API hardening and the backend's first automated test suite | [Eraj67/CodeBloom#4](https://github.com/Eraj67/CodeBloom/pull/4) |
| OWASP legacy2mcp | Enterprise integration · MCP security | Read-only SAP adapter, FHIR connection guide and CapabilityStatement discovery | [#177](https://github.com/OWASP/legacy2mcp/pull/177) · [#173](https://github.com/OWASP/legacy2mcp/pull/173) · [#303](https://github.com/OWASP/legacy2mcp/pull/303) |
| OWASP legacy2mcp (SOAP) | Application security · XML Signature | Sign SOAP requests and verify signed responses, including timestamp freshness checks | [#201](https://github.com/OWASP/legacy2mcp/pull/201) · [#207](https://github.com/OWASP/legacy2mcp/pull/207) |
| OWASP legacy2mcp (CORBA) | Enterprise integration · MCP security | Expose allowlisted IDL operations as typed tools | [#548](https://github.com/OWASP/legacy2mcp/pull/548) |
| OWASP legacy2mcp (RMI) | Java integration · MCP security | Expose explicitly allowlisted Java RMI methods as typed tools | [#488](https://github.com/OWASP/legacy2mcp/pull/488) |
| FindMyGSoC | Contributor experience · Windows | Document local PowerShell setup and edge-function development | [#2150](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2150) |
| OWASP cve-lite-cli | Supply-chain security · npm dependency identity | Correct workspace directness and resolve npm aliases by canonical registry name | [#1926](https://github.com/OWASP/cve-lite-cli/pull/1926) · [#1983](https://github.com/OWASP/cve-lite-cli/pull/1983) |

## Impact of my merged PRs

- Fixed misleading zero-valued task-slot and poller counts in Temporal worker heartbeats.
- Added a performance-regression measurement surface to a multimodal video-indexing system.
- Added 105 backend tests while fixing authentication, upload, routing, and error-handling defects.
- Worked through upstream review: the Temporal contribution was redesigned after requested changes, then approved and merged.
- Added a typed, allowlist-only SAP RFC/BAPI adapter that prevents arbitrary model-controlled calls and keeps write transactions disabled.
- Published a live-verified FHIR integration guide and added conservative CapabilityStatement discovery for advertised read and search operations.
- Added SOAP XML Signature with RSA-SHA256/SHA-256, separate client and service certificates, downgrade protection, and fail-closed response verification.
- Added typed CORBA tools with explicit write gates, isolated execution and timeout recovery.
- Added typed Java RMI tools with explicit write gating, restricted connections, and deserialization filtering.
- Documented Windows local setup for FindMyGSoC, including how to run its edge functions.
- Corrected npm workspace license classification so declared dependencies remain direct while nested copies remain transitive.
- Fixed license lookups for npm aliases while preserving the installed alias in user-facing findings.

---

## 1. Temporal Rust SDK — correct labelled heartbeat metrics

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/temporalio/sdk-rust/pull/1593)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust)
![Observability](https://img.shields.io/badge/Focus-Observability-8b5cf6?style=flat-square)
![Change](https://img.shields.io/badge/Change-5_files-64748b?style=flat-square)

**Merged:** 9 October 2026  
**Pull request:** [temporalio/sdk-rust#1593](https://github.com/temporalio/sdk-rust/pull/1593)  
**Scope:** Rust · metrics architecture · worker observability · regression testing

### Problem

Workers using a buffered or custom metrics backend could be actively processing work while their labelled heartbeat metrics still reported zero task slots and zero pollers. Unlabelled totals remained correct, making the failure subtle: the worker was healthy, but the server received incorrect capacity and poller information.

Heartbeat accounting depended on reading labels back from backend-owned metric attributes. That worked for backends whose attributes Core understood, but buffered attributes could be opaque or deferred. In the Python bridge, reading them directly could also require taking the GIL, defeating the buffered design.

### Solution

The merged design decouples heartbeat accounting from backend attribute introspection:

- Introduced a Core-owned labelled heartbeat gauge.
- Kept the label-to-counter mapping inside Core.
- Selected the correct heartbeat counter from the raw labels already available when a metrics context is extended.
- Allowed cloned gauges to target independent in-memory heartbeat counters.
- Added unit and integration regression coverage for opaque/custom metric attributes.
- Added changelog entries describing the corrected behavior.

The initial approach was challenged during review because it placed backend-specific attribute handling too low in Core. I reworked the implementation around a backend-independent design, addressed the review feedback, and received final approval.

### Impact

Workers using buffered or custom metrics backends now report accurate task-slot and poller counts instead of silently retaining zero-valued defaults. The fix resolved the associated Python SDK issue while preserving a language-agnostic Core design.

**Merged change:** 5 files, 402 additions, 215 deletions.

---

## 2. VidXP — reproducible indexing-latency benchmark

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/grayhatdevelopers/vidxp/pull/128)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Performance](https://img.shields.io/badge/Focus-Performance_Engineering-f59e0b?style=flat-square)
![Tests](https://img.shields.io/badge/Tests-39-8250df?style=flat-square&logo=pytest)

**Merged:** 14 September 2026  
**Pull request:** [grayhatdevelopers/vidxp#128](https://github.com/grayhatdevelopers/vidxp/pull/128)  
**Scope:** Python · benchmarking · video pipelines · regression detection

### Problem

VidXP had quality adapters for datasets such as DiDeMo and HiREST, but no repeatable way to measure indexing latency or detect performance regressions. Model or architecture changes could affect scene, actor, dialogue, decoding, transcription, or storage performance without leaving comparable evidence.

A useful benchmark also had to distinguish hermetic synthetic workloads from real-media workloads; otherwise results from different corpora, modalities, or environments could be compared as if they were equivalent.

### Solution

Added the `vidxp benchmark index-latency` command and its supporting benchmark framework:

- Deterministic synthetic FFmpeg media for cheap, repeatable runs.
- Real-media mode for prepared DiDeMo videos and arbitrary media directories.
- Per-stage wall time, throughput, whole-process peak RSS, and repetition summaries.
- Baseline regression detection with configurable tolerance.
- Corpus signatures that reject incompatible synthetic-versus-real comparisons.
- Git revision, environment, corpus, modality, and runtime fingerprints in reports.
- Real Whisper transcription for dialogue benchmarks rather than silently substituting synthetic text.
- Full protocol, schema, limitations, and evidence rules in the benchmarking documentation.
- 39 focused tests covering validation, corpus discovery, aggregation, baseline comparison, overrides, and real/synthetic isolation.

### Impact

Maintainers gained a reproducible measurement surface for evaluating performance changes and identifying regressions. The benchmark supports fast synthetic checks as well as realistic media workloads, while explicitly preventing invalid cross-corpus comparisons.

**Merged change:** 5 files, 2,018 additions, including 688 lines of tests and 217 lines of benchmarking documentation.

---

## 3. CodeBloom — backend hardening and first automated test suite

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/Eraj67/CodeBloom/pull/4)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Backend_Security-dc2626?style=flat-square)
![Tests](https://img.shields.io/badge/Tests-105-8250df?style=flat-square&logo=vitest)

**Merged:** 21 August 2026  
**Pull request:** [Eraj67/CodeBloom#4](https://github.com/Eraj67/CodeBloom/pull/4)  
**Scope:** TypeScript · Express · Prisma · authentication · API testing

### Problem

The backend had several user-facing correctness and security problems and no automated regression suite. Examples included:

- Clearing optional profile fields returned a validation error.
- Avatar URLs pointed at the frontend origin and returned 404.
- Invalid avatar types produced a server error instead of a client error.
- A saved contact message could still return 502 when email delivery failed.
- Password changes did not invalidate existing sessions.
- Authentication endpoints were not rate limited.
- A general course route could shadow the lesson-detail route.
- The frontend loaded a misspelled authentication script path.

Without tests, fixing one path offered little protection against regressions elsewhere.

### Solution

Hardened the API across validation, authentication, uploads, routing, and failure handling:

- Allowed nullable optional profile fields through validation and persistence.
- Built avatar URLs from the API request origin.
- Converted upload validation failures into correct 400 responses.
- Made email delivery failure non-destructive after a contact message is saved.
- Added rate limits to login, signup, and password endpoints.
- Normalized email addresses consistently.
- Added a token-version mechanism so password changes invalidate active sessions.
- Added Helmet security headers and corrected cross-origin avatar behavior.
- Fixed route ordering, cookie lifetime derivation, seed data, and the frontend script path.
- Added the backend's first automated suite: 105 Vitest and Supertest tests across 14 files, covering validators, middleware, services, and routes.

### Impact

The contribution fixed concrete production-facing failures, strengthened session and endpoint security, and gave the backend a regression safety net for future work. Authentication, profiles, uploads, course routing, progress, and contact handling became test-backed instead of relying on manual verification.

**Merged change:** 36 files changed; 105 tests added.

---

## 4. OWASP legacy2mcp — safe enterprise integration

[![SAP PR](https://img.shields.io/badge/SAP_Adapter-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/legacy2mcp/pull/177)
[![FHIR PR](https://img.shields.io/badge/FHIR_Guide-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/legacy2mcp/pull/173)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Safe_MCP_Tools-dc2626?style=flat-square)
![Tests](https://img.shields.io/badge/Adapter_Tests-16-8250df?style=flat-square&logo=pytest)

**Merged:** 2–3 December 2026  
**Pull requests:** [OWASP/legacy2mcp#177](https://github.com/OWASP/legacy2mcp/pull/177) · [OWASP/legacy2mcp#173](https://github.com/OWASP/legacy2mcp/pull/173)  
**Scope:** Python · Model Context Protocol · SAP RFC/BAPI · FHIR · safety boundaries

### Problem

Enterprise systems need narrow, auditable integrations rather than generic tools that let a model choose any remote operation. SAP RFC/BAPI access was not available, and a generic RFC tool would have exposed dangerous write and transaction functions. FHIR users faced a different integration gap: HAPI published useful metadata outside the OpenAPI paths that automatic discovery probed, so the default flow produced an empty scaffold without explaining the safe manual path.

### Solution

For SAP, I added the first read-only RFC/BAPI adapter slice:

- Exposed one typed MCP tool per explicitly allowlisted read function.
- Generated closed JSON schemas from PyRFC metadata, including nested structures and tables.
- Preserved SAP decimal, NUMC, date, time, and binary values without lossy conversion.
- Rejected `RFC_READ_TABLE`, transaction helpers, name collisions, and undeclared write intent.
- Kept configured write functions hidden even when write operations are enabled.
- Opened and closed a separate connection per tool call, applied timeouts, and converted BAPI error returns into clean adapter errors.

For FHIR, I added a live-verified connection guide and later implemented CapabilityStatement discovery in [#303](https://github.com/OWASP/legacy2mcp/pull/303):

- Documented the exact REST initialization flow and why HAPI's OpenAPI document is not discovered automatically.
- Showed contract-based discovery through `/api-docs`, including the need to reduce 4,611 discovered operations before exposure.
- Supplied a tested read-only allowlist for CapabilityStatement access and a narrow synthetic patient-count search.
- Covered bearer tokens, PHI exposure, audit-log arguments and error URLs, pagination, media types, and search semantics.

### Impact

Maintainers gained a safety-first SAP adapter with explicit, reviewable tool boundaries and an honest FHIR onboarding path grounded in live verification. The SAP adapter added 16 focused tests and passed the 601-test project suite. Live SAP validation and write transactions remain deliberately deferred; that limitation is documented rather than hidden.

**Merged change:** 13 files across two PRs, 1,388 additions and 10 deletions.

---

## 5. OWASP legacy2mcp — SOAP WS-Security XML Signature

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/legacy2mcp/pull/201)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Security](https://img.shields.io/badge/Focus-XML_Signature-dc2626?style=flat-square)
![Tests](https://img.shields.io/badge/Focused_Tests-32-8250df?style=flat-square&logo=pytest)

**Merged:** 4 and 14 December 2026  
**Pull requests:** [OWASP/legacy2mcp#201](https://github.com/OWASP/legacy2mcp/pull/201) · [OWASP/legacy2mcp#207](https://github.com/OWASP/legacy2mcp/pull/207)  
**Scope:** Python · SOAP · WS-Security · XML Signature · transport hardening

### Problem

The SOAP adapter supported mutual TLS and UsernameToken authentication, but it could not sign request content or authenticate signed responses. PasswordText credentials also needed an explicit transport boundary so they could never cross plain HTTP or an HTTPS-to-HTTP redirect.

### Solution

Added an optional, closed XML Signature configuration:

- Signs the SOAP Body and a fresh Timestamp with RSA-SHA256 and SHA-256.
- Verifies responses with a separately configured service certificate rather than the client certificate.
- Rejects unsigned, modified, weakly signed, ambiguously signed, and empty responses when verification is enabled.
- Ensures the signature covers the exact SOAP Body Zeep deserializes.
- Resolves keys, certificates, and passwords only through named environment variables.
- Refuses PasswordText over plain HTTP and redirect downgrades.
- Hides non-SOAP WSDL bindings when WS-Security is active and invokes the exact discovered service and port.
- Adds an optional `legacy2mcp[wsse]` dependency, offline fixtures, documentation, examples, and a dedicated CI job.

### Impact

The adapter can now authenticate selected SOAP content in both directions and fails closed when response verification is enabled. The contribution added 32 focused security tests; the full project validation reported 751 passing tests and 4 skips. The documented boundary remains explicit: XML Signature does not encrypt messages, the service certificate is pinned rather than chain-validated, and the work has not yet been tested against a live external SOAP service.

The follow-up verifies signed response timestamp freshness when a timestamp is present and lets deployments require one. It also validates signing credentials at startup and reports unsigned SOAP faults more clearly.

**Initial merged change:** 14 files, 1,139 additions and 43 deletions.

---

## 6. OWASP cve-lite-cli — correct npm dependency identity and workspace classification

[![Workspace PR](https://img.shields.io/badge/Workspaces-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/cve-lite-cli/pull/1926)
[![Alias PR](https://img.shields.io/badge/npm_Aliases-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/cve-lite-cli/pull/1983)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supply Chain](https://img.shields.io/badge/Focus-Supply_Chain_Security-f59e0b?style=flat-square)
![Validation](https://img.shields.io/badge/Tests-5%2C636_Passing-8250df?style=flat-square)

**Merged:** 2–6 December 2026  
**Pull requests:** [OWASP/cve-lite-cli#1926](https://github.com/OWASP/cve-lite-cli/pull/1926) · [OWASP/cve-lite-cli#1983](https://github.com/OWASP/cve-lite-cli/pull/1983)  
**Scope:** TypeScript · npm lockfiles · aliases · workspaces · software composition analysis

### Problem

The license classifier identified direct dependencies using names from only the root lockfile entry. That missed dependencies declared by npm workspace members and could also classify unrelated nested copies incorrectly. In a monorepo, the same package name can appear at several lockfile paths, so name-only matching is not enough to distinguish a workspace's direct dependency from a transitive copy.

A separate identity problem affected non-npm lockfiles: when an installed alias such as `my-alias` pointed to a canonical package such as `real-gpl-pkg`, registry metadata was fetched under the alias instead of the real registry name. That could hide the package's actual license while the finding still needed to remain understandable in terms of the installed alias.

### Solution

The merged fix makes classification path-aware:

- Resolves each root or workspace declaration to its exact npm lockfile path.
- Selects the nearest installed copy for each declaration.
- Matches npm workspace patterns with compatible glob and negation behavior.
- Excludes ordinary local file dependencies from workspace classification.
- Adds regression coverage for workspace declarations, nested copies, ancestor resolution, and workspace pattern edge cases.
- Resolves npm aliases to the canonical registry package for metadata lookup.
- Preserves the installed alias in emitted findings so users can map results back to their manifest.

### Impact

License findings now report dependencies declared by workspace members as direct while preserving transitive classification for nested copies used through other packages. Alias lookups use the canonical package's license metadata without losing the name users recognize from their manifest. The workspace validation passed 288 suites and 5,636 tests; the alias follow-up passed 297 suites and 5,836 tests.

**Merged change:** Across two PRs, 7 file changes, 286 additions and 11 deletions.

---

## 7. OWASP legacy2mcp — allowlisted Java RMI tools

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/legacy2mcp/pull/488)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk)
![Security](https://img.shields.io/badge/Focus-MCP_Security-dc2626?style=flat-square)
![Tests](https://img.shields.io/badge/RMI_Tests-25-8250df?style=flat-square&logo=pytest)

**Merged:** 29 December 2026

**Pull request:** [OWASP/legacy2mcp#488](https://github.com/OWASP/legacy2mcp/pull/488)

**Scope:** Java · Python · RMI · MCP · security boundaries

### Problem

Java RMI services need a way to expose specific remote methods through MCP. A generic remote invocation tool would make it difficult to constrain the target method, overload and write behavior. RMI serialization and stub-advertised endpoints also require explicit trust boundaries.

### Solution

- Added a Python adapter and Java bridge that derive closed tool schemas from configured remote interfaces and method signatures.
- Required explicit write declarations and hid write tools unless the operator enables write operations.
- Installed a deserialization filter before registry lookup and restricted connections to configured hosts and ports.
- Added configuration examples, security guidance, a packaged Java helper and a dedicated CI job.
- Ran 25 focused RMI tests against the installed wheel with JDK 21 and a loopback registry, covering overloads, write gating, auditing and rejection of unexpected stubs and redirects.

### Impact

Operators can expose a reviewed subset of Java RMI methods as typed MCP tools. The documentation explains plain JRMP trust assumptions and how to handle writes whose outcome is unknown after a timeout. Validation used a local registry; live enterprise deployment remains unverified.

**Merged change:** 13 files, 960 additions, 1 deletion.

---

## 8. FindMyGSoC — Windows local setup

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2150)
![Documentation](https://img.shields.io/badge/Focus-Documentation-0969da?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-PowerShell-0078D4?style=flat-square&logo=windows)

**Merged:** 26 December 2026

**Pull request:** [S3DFX-CYBER/FindMyGSoC#2150](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2150)

**Scope:** Contributor documentation · PowerShell · local development

### Problem

Windows contributors could hit an execution-policy error when running the documented `npx` command. The local setup guide also left the distinction between serving static pages and running the site's edge functions unclear.

### Solution

- Added PowerShell instructions using the `npx.cmd` shim and documented the CurrentUser execution-policy option.
- Added a Python HTTP server alternative for serving the static site.
- Documented Vercel CLI commands for testing edge functions locally and preserved the existing macOS and Linux instructions.
- Ran the project tests and lint checks locally. The PR noted existing data-validation errors on main and that the Windows commands were checked against documentation.

### Impact

Windows contributors have a documented route to preview the site and a separate development workflow for testing edge functions. The instructions were not executed on a Windows machine during validation.

**Merged change:** One documentation file, 32 additions.

---

## 9. OWASP legacy2mcp — typed CORBA tools

[![Merged](https://img.shields.io/badge/PR-Merged-2ea44f?style=flat-square&logo=github)](https://github.com/OWASP/legacy2mcp/pull/548)
![Integration](https://img.shields.io/badge/Focus-CORBA_IDL-8b5cf6?style=flat-square)
![Security](https://img.shields.io/badge/Focus-MCP_Security-dc2626?style=flat-square)
![Tests](https://img.shields.io/badge/CORBA_Tests-19-8250df?style=flat-square&logo=pytest)

**Merged:** 30 December 2026

**Pull request:** [OWASP/legacy2mcp#548](https://github.com/OWASP/legacy2mcp/pull/548)

**Scope:** Python · CORBA · IDL · MCP · process isolation

### Problem

CORBA services expose operations through IDL interfaces. An MCP integration needs to map selected operations and their parameter types into tool schemas while keeping write access explicit. Long-running calls also need a recovery path that avoids automatically repeating a write whose outcome may be unknown.

### Solution

- Added one typed MCP tool per allowlisted IDL operation, with closed schemas for inputs and nested objects.
- Supported targets from an environment-held IOR or a fixed Naming Service endpoint and name path.
- Returned operation results alongside named out and inout parameters. Unsupported operations are skipped with a review warning.
- Required an explicit write declaration and a separate adapter setting before write tools become visible.
- Isolated the ORB in a helper process. On timeout, the adapter discards the helper and its pipes, then starts a fresh helper and checks for schema changes on the next call. It never automatically retries a timed-out write.
- Added sample configuration, adapter documentation, and a packaged-wheel integration job.

### Impact

Operators can expose a reviewed subset of CORBA operations through typed MCP tools. The installed-wheel tests passed against a loopback omniORBpy servant, including a read, an enabled write and a subsequent read confirming the change. All 13 PR checks passed, including the [CORBA integration job](https://github.com/OWASP/legacy2mcp/actions/runs/52814461071/job/163484208691). Direct IOR resolution was tested locally. Naming Service resolution and live vendor interoperability remain unverified.

**Merged change:** 21 files, 1,063 additions, 3 deletions.

---

## Other recent merged contributions

| Project | Merged contribution | Evidence |
| --- | --- | --- |
| OpenMS benchmarking | Extended the CI coverage guard to track shell contract tests and reject exclusions for tests already run in CI. | [OpenMS/OpenMS-benchmarking#36](https://github.com/OpenMS/OpenMS-benchmarking/pull/36) |
| ML4SCI DeepLense AI Scientist | Fixed the super-resolution report layout so run lineage, judge comparisons, and total training time display in their intended sections. | [ML4SCI/DeepLense-AI-Scientist#428](https://github.com/ML4SCI/DeepLense-AI-Scientist/pull/428) |
| OWASP cve-lite-cli | Added integration tests that verify the unknown-severity gate fails first-time ratchet runs for single- and multi-folder scans while still writing baselines. | [OWASP/cve-lite-cli#2127](https://github.com/OWASP/cve-lite-cli/pull/2127) |
| OpenMS benchmarking | Validated nightly-run selections and timestamps before recovery work starts, returning clear errors for invalid inputs. | [OpenMS/OpenMS-benchmarking#57](https://github.com/OpenMS/OpenMS-benchmarking/pull/57) |
| FindMyGSoC | Removed an unused empty organization statistics dataset and cleaned up its validator and refresh workflow references. | [S3DFX-CYBER/FindMyGSoC#2148](https://github.com/S3DFX-CYBER/FindMyGSoC/pull/2148) |
| ML4SCI DeepLense AI Scientist | Corrected the Experiment Planner status to show that it is on `main`, with direct links to the implementation and tests. | [ML4SCI/DeepLense-AI-Scientist#102](https://github.com/ML4SCI/DeepLense-AI-Scientist/pull/102) |
| OpenMS benchmarking | Replaced a hardcoded landing-page submission count with the total from the same pinned snapshot used by the generated detail page, plus a regression test and CI coverage. | [OpenMS/OpenMS-benchmarking#44](https://github.com/OpenMS/OpenMS-benchmarking/pull/44) |
| OWASP legacy2mcp | Added SOAP mutual TLS and WS-Security UsernameToken support. | [OWASP/legacy2mcp#189](https://github.com/OWASP/legacy2mcp/pull/189) |
| OWASP cve-lite-cli | Added an opt-in CI gate for unknown-severity findings. | [OWASP/cve-lite-cli#2074](https://github.com/OWASP/cve-lite-cli/pull/2074) |
| OpenMS benchmarking | Made fixture provenance checks return a failure if any fixture comparison reports a mismatch. | [OpenMS/OpenMS-benchmarking#53](https://github.com/OpenMS/OpenMS-benchmarking/pull/53) |

---

### Additional merged PRs in the reporting period

| Project | Merged work | Evidence |
| --- | --- | --- |
| LinkedKraft (private repository) | Restored the provenance-aware Voice DNA corpus and independent writing scores, modernized configuration, and organized project domains and tests. | [#38](https://github.com/Linkedkraft/Linkedkraft/pull/38) · [#37](https://github.com/Linkedkraft/Linkedkraft/pull/37) · [#35](https://github.com/Linkedkraft/Linkedkraft/pull/35) · [#28](https://github.com/Linkedkraft/Linkedkraft/pull/28) |
| CodeBloom | Added the backend API, improved profiles and authentication, documented backend architecture and remaining tasks, and updated environment configuration. | [#2](https://github.com/Eraj67/CodeBloom/pull/2) · [#3](https://github.com/Eraj67/CodeBloom/pull/3) · [#21](https://github.com/Eraj67/CodeBloom/pull/21) · [#26](https://github.com/Eraj67/CodeBloom/pull/26) · [#28](https://github.com/Eraj67/CodeBloom/pull/28) |
| result-kit | Exported expectOk and expectErr assertion helpers. | [#58](https://github.com/alifaroo-q/result-kit/pull/58) |
| devtasks | Added Docker configuration generation and a gitignore file. | [#368](https://github.com/shamilahmdt/devtasks/pull/368) · [#370](https://github.com/shamilahmdt/devtasks/pull/370) |

## Upstream repository statistics

Between 14 December 2025 and 14 December 2026, seven repositories I contributed to each accepted PRs from at least 20 distinct external contributors. The counts cover all qualifying authors in each repository. The final column links to an example of my merged PR work in that project.

| Upstream repository | Repository-wide count of external contributors with merged PRs | Example of my merged PR work |
| --- | ---: | --- |
| [zero-to-mastery/start-here-guidelines](https://github.com/zero-to-mastery/start-here-guidelines) | [291](https://github.com/zero-to-mastery/start-here-guidelines/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#23906](https://github.com/zero-to-mastery/start-here-guidelines/pull/23906) |
| [shamilahmdt/devtasks](https://github.com/shamilahmdt/devtasks) | [121](https://github.com/shamilahmdt/devtasks/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#380](https://github.com/shamilahmdt/devtasks/pull/380) |
| [OWASP/cve-lite-cli](https://github.com/OWASP/cve-lite-cli) | [110](https://github.com/OWASP/cve-lite-cli/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#2074](https://github.com/OWASP/cve-lite-cli/pull/2074) |
| [younisdev/dyvix-ui](https://github.com/younisdev/dyvix-ui) | [65](https://github.com/younisdev/dyvix-ui/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#330](https://github.com/younisdev/dyvix-ui/pull/330) |
| [temporalio/sdk-rust](https://github.com/temporalio/sdk-rust) | [62](https://github.com/temporalio/sdk-rust/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#1593](https://github.com/temporalio/sdk-rust/pull/1593) |
| [ML4SCI/DeepLense-AI-Scientist](https://github.com/ML4SCI/DeepLense-AI-Scientist) | [56](https://github.com/ML4SCI/DeepLense-AI-Scientist/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#102](https://github.com/ML4SCI/DeepLense-AI-Scientist/pull/102) |
| [SandeepVashishtha/Eventra](https://github.com/SandeepVashishtha/Eventra) | [At least 21](https://github.com/SandeepVashishtha/Eventra/pulls?q=is%3Apr%20is%3Amerged%20merged%3A2025-12-14..2026-12-14) | [#10309](https://github.com/SandeepVashishtha/Eventra/pull/10309) |

Contributor counts use GitHub’s PR author association. Each human account is counted once per repository, with owners, members, and collaborators excluded. Eventra’s figure is a lower bound from the PRs reviewed.

**Repository-level OpenSSF Criticality Score.** OpenSSF’s July 2025 dataset gives `zero-to-mastery/start-here-guidelines` a score of **0.59097**. [OpenSSF data snapshot](https://github.com/ossf/criticality_score/blob/main/data/20250725_all.csv.gz)

---

## How I approach upstream work

1. Reproduce the behavior and isolate the root cause.
2. Understand the existing architecture before choosing the change boundary.
3. Add regression coverage that fails without the fix.
4. Document validation commands, limitations, and migration effects.
5. Respond to review by improving the design, not merely making the diff pass.
6. Count a contribution here only after it is merged upstream.

---

<div align="center">

### Let's connect

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/Mahnoor-Zaffar)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0ea5e9?style=for-the-badge&logo=vercel)](https://www.mahnoorzaffar.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mahnoor-zaffar/)

<sub>Built from upstream evidence, not self-reported contribution counts.</sub>

</div>
