# Open Source Contributions

A verified record of my merged contributions to upstream projects. Each entry links to the original pull request and explains the engineering problem, the solution that landed, and its impact.

> Last verified: 28 November 2026. This page counts merged upstream work only; open or unmerged proposals are not included.

## At a glance

| Project | Area | Contribution | Evidence |
| --- | --- | --- | --- |
| Temporal Rust SDK | Distributed systems · observability | Correct worker-heartbeat metrics for buffered and custom metrics backends | [temporalio/sdk-rust#1593](https://github.com/temporalio/sdk-rust/pull/1593) |
| VidXP | Video intelligence · performance engineering | Reproducible indexing-latency benchmark with real and synthetic media | [grayhatdevelopers/vidxp#128](https://github.com/grayhatdevelopers/vidxp/pull/128) |
| CodeBloom | Backend engineering · security · testing | API hardening and the backend's first automated test suite | [Eraj67/CodeBloom#4](https://github.com/Eraj67/CodeBloom/pull/4) |

## Impact highlights

- Fixed misleading zero-valued task-slot and poller counts in Temporal worker heartbeats.
- Added a performance-regression measurement surface to a multimodal video-indexing system.
- Added 105 backend tests while fixing authentication, upload, routing, and error-handling defects.
- Worked through upstream review: the Temporal contribution was redesigned after requested changes, then approved and merged.

---

## Temporal Rust SDK — correct labelled heartbeat metrics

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

## VidXP — reproducible indexing-latency benchmark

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

## CodeBloom — backend hardening and first automated test suite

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

## How I approach upstream work

1. Reproduce the behavior and isolate the root cause.
2. Understand the existing architecture before choosing the change boundary.
3. Add regression coverage that fails without the fix.
4. Document validation commands, limitations, and migration effects.
5. Respond to review by improving the design, not merely making the diff pass.
6. Count a contribution here only after it is merged upstream.

## Contact

- [GitHub](https://github.com/Mahnoor-Zaffar)
- [Portfolio](https://www.mahnoorzaffar.dev/)
- [LinkedIn](https://www.linkedin.com/in/mahnoor-zaffar/)
