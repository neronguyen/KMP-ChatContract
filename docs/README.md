# KMP-ChatContract — Architecture & Design Registry

This is the unified documentation index for `KMP-ChatContract`, serving as the **Single Source of Truth (SSOT)** for C4
Level 1/2 architecture, cross-repository client–server wire flows, and Elephant-and-Goldfish Model (EGM) technical
design documents.

> **Start here**: the Doc Map below says which file answers which question for all three repos. Global git/AI rules:
> `~/.gemini/config/AGENTS.md`.

---

## 0. Doc Map (Ecosystem SSOT)

*One question → one home. If a new document doesn't answer a new question, don't create it — extend the existing home.*

| #  | Question                                                 | Lives in                                                                    | Owner                       | Changes when                                                           | Agent loads when                 | Enforced by                                        |
|----|----------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------|------------------------------------------------------------------------|----------------------------------|----------------------------------------------------|
| 1  | How do I work with AI (modes, gates, ownership)?         | `~/.gemini/config/AGENTS.md` (global, all projects)                         | Me                          | Rarely, deliberately                                                   | Always (auto-loaded)             | 1-line mode at chat start; PR Ownership Note       |
| 2  | Why does this project exist, and what is non-negotiable? | [`CONSTITUTION.md`](./CONSTITUTION.md)                                      | Me                          | Rarely, by deliberate PR                                               | Before any plan                  | Decision filter in every plan; EGM zoom-out review |
| 3  | How does a change go from idea to merged `main`?         | [`WORKFLOW.md`](./WORKFLOW.md)                                              | Me                          | When the process hurts                                                 | Before planning or branching     | GitHub ruleset, CI, PR template                    |
| 4  | What are we doing now / next?                            | Linear (`CHAT-<num>`)                                                       | Me                          | Daily                                                                  | When picking a task              | Branch/commit/PR naming (WORKFLOW §5)              |
| 5  | What must an agent know before touching this repo?       | `<repo>/AGENTS.md` (short; links here)                                      | Me approves, agent proposes | When a boundary or command changes                                     | Always (auto-loaded)             | `./scripts/verify.sh`, architecture tests          |
| 6  | Where is every doc and diagram?                          | `<repo>/docs/README.md` (this map lives only in Contract)                   | Shared                      | When a doc is added/renamed/retired                                    | When navigating                  | PR checklist "docs per Doc Map"                    |
| 7  | What does this module promise?                           | `<module>/README.md` (Interface · Invariants · Side Effects · Verification) | Shared                      | Same PR as the module change                                           | Before editing the module        | Module contract invariant + module tests           |
| 8  | What is on the wire?                                     | `KMP-ChatContract` Kotlin modules (+ generated Backend `docs/openapi.json`) | Me                          | Contract-change PR only                                                | Before any API/WS change         | `apiCheck`, golden error-code snapshots            |
| 9  | Why was this design chosen?                              | `<repo>/docs/adr/NNNN-*.md` (ADR) · `<repo>/docs/designs/<slug>.md` (Tech Design) | Me decide, agent drafts     | Once per qualifying change (WORKFLOW §1), then frozen as `Accepted`/`Implemented` | When touching that area          | WORKFLOW §1 + scaffolding pruning (§3)             |
| 10 | How does this flow or state lifecycle behave?            | `docs/architecture/specifications/**/*.archify.json` + rendered assets      | Shared                      | With the flow change (`[PLANNED]` → `[AS-IS]`)                         | Before changing a lifecycle/flow | `sync-archify.sh --check` in CI + asserting tests  |
| 11 | How do I run, verify, deploy?                            | Root `README.md`; Backend `docs/DEPLOYMENT.md`                              | Shared                      | With script/infra changes                                              | When running anything            | CI workflows                                       |
| 12 | What did I learn, what do I still owe?                   | PR Ownership Note → learning-debt log (location set by the global rule)     | Me                          | Every PR                                                               | Never auto-loaded                | PR template                                        |

**Precedence when documents conflict**: global AGENTS.md (git/AI safety) > CONSTITUTION > WORKFLOW > repo AGENTS.md >
module README > design docs. Design docs are historical records, not live rules.

**spec-kit equivalence (for agents)**: `constitution.md` ≈ CONSTITUTION.md · `spec.md` + `plan.md` ≈
`docs/designs/<slug>.md` · `tasks.md` ≈ Linear issues (one slice per PR). We do not add `.specify/` or `tasks.md`.

---

## 1. System & Container Architecture (C4 Level 1 & Level 2)

| Diagram                         | Level      | Status    | Specification (JSON)                                                                       | Interactive Viewer (HTML)                                                     | Static Assets (Dark / Light)                                                                             |
|---------------------------------|------------|-----------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Chat System Context**         | C4 Level 1 | `[AS-IS]` | [`system-context.archify.json`](./architecture/specifications/system-context.archify.json) | [`c4-system-context.html`](./architecture/interactive/c4-system-context.html) | [Dark](./architecture/assets/SystemContext.png) · [Light](./architecture/assets/SystemContext.light.png) |
| **Chat Container Architecture** | C4 Level 2 | `[AS-IS]` | [`containers.archify.json`](./architecture/specifications/containers.archify.json)         | [`c4-containers.html`](./architecture/interactive/c4-containers.html)         | [Dark](./architecture/assets/Containers.png) · [Light](./architecture/assets/Containers.light.png)       |

---

## 2. Cross-Repository Wire Flows & Lifecycles (Master SSOT)

| Flow Name                         | Type       | Status    | Specification & Artifacts                                                                                                                                                                                                                                          | Linked Design Spec | Asserting Test Suite                                                     |
|-----------------------------------|------------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|--------------------------------------------------------------------------|
| **WebSocket Lifecycle & Backoff** | `sequence` | `[AS-IS]` | [Spec](./architecture/specifications/flows/ws-lifecycle.sequence.archify.json) · [Viewer](./architecture/interactive/flows/ws-lifecycle.html) · [Dark](./architecture/assets/ws-lifecycle.png) · [Light](./architecture/assets/ws-lifecycle.light.png)             | —                  | `:core:network` MockWebServer WS Suite & `RealtimeConnectionManagerTest` |
| **Single-Flight Token Refresh**   | `sequence` | `[AS-IS]` | [Spec](./architecture/specifications/flows/token-refresh.sequence.archify.json) · [Viewer](./architecture/interactive/flows/token-refresh.html) · [Dark](./architecture/assets/token-refresh.png) · [Light](./architecture/assets/token-refresh.light.png)         | —                  | `TokenAuthenticatorTest` & `RetrofitNetworkWireTest`                     |
| **Optimistic Send & Idempotency** | `sequence` | `[AS-IS]` | [Spec](./architecture/specifications/flows/optimistic-send.sequence.archify.json) · [Viewer](./architecture/interactive/flows/optimistic-send.html) · [Dark](./architecture/assets/optimistic-send.png) · [Light](./architecture/assets/optimistic-send.light.png) | —                  | `ChatMessageRepositoryImplTest` & Backend `ChatWebSocketHandlerTest`     |
| **Numeric OTP Verification & Lockout** | `sequence` | `[AS-IS]`   | [Spec](./architecture/specifications/flows/otp-verification.sequence.archify.json) · [Viewer](./architecture/interactive/flows/otp-verification.html) · [Dark](./architecture/assets/otp-verification.png) · [Light](./architecture/assets/otp-verification.light.png) | [otp-email-verification](designs/otp-email-verification.md) | Backend `EmailVerificationServiceTest` & `:feature:auth` UI Tests |

---

## 3. Technical Design Documents (EGM)

| Design Document                                                                          | Date       | Status        | Target Modules                                                 | Linked Archify Specs                                                                        | Summary                                                                              |
|------------------------------------------------------------------------------------------|------------|---------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [**6-Digit OTP Email Verification & Password Reset**](designs/otp-email-verification.md) | 2026-11-12 | `Implemented` | `:contract:auth`, `:validation:auth`, `:user`, `:feature:auth` | [`otp-verification`](./architecture/specifications/flows/otp-verification.sequence.archify.json) | Cross-repo migration from email deep links to 6-digit OTP backed purely by Redisson. |
