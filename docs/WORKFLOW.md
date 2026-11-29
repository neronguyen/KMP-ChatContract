# Nero Chat — Workflow (Idea → Merged main)

*Operational rules shared across `KMP-ChatContract`, `KMP-ChatBackend`, and `Android-ChatApp`.*
*For durable architectural principles and the Mandatory Agent Planning Protocol, see [
`CONSTITUTION.md`](./CONSTITUTION.md).*

---

## 1. Architecture Decision Records (ADR) & Optional EGM Critic

Before writing design docs or code, run **Gate 1 (`G1 Map`, ≤ 25 lines)** from `~/.gemini/config/AGENTS.md` so the human chooses the core trade-offs first.

1. **Default Design Record — Short ADR (`≤ 40` lines)**:
   - Record durable architectural decisions in `<repo>/docs/adr/NNNN-<slug>.md` (`Context` → `Decision` → `Positive / Negative Outcomes`), modeled on lightweight ADRs. Pair with an Archify flow spec (§2.2) whenever changing a wire/state lifecycle. Never embed line-by-line code or phase-by-phase file edit scripts.
   - **No RFCs in solo repos:** Global `AGENTS.md` Gate 1 (`≤ 25`-line Map) replaces multi-person RFC proposals.
   - **Skip ADRs / Tech Designs** (the PR `Ownership Note` is sufficient) for localized bug fixes, test expansions, internal refactors, routine infra/CI maintenance, or features that preserve existing module boundaries and wire contracts.
2. **Rare Escape Hatch — Short Tech Design (`≤ 150` lines) + Optional `/egm-review` Critic (After G1 Only)**:
   - Use a concise Tech Design in `<repo>/docs/designs/<slug>.md` (`≤ 150` lines — wire contracts, edge-case invariants, rollout order only; zero step-by-step code) and optionally invoke `/egm-review` **only after** the human picks trade-offs in G1, and **only** for high-cost reversal risk across repos:
     - A new cross-repo wire contract or breaking schema/migration rollout (`KMP-ChatContract` + Backend + Android)
     - A non-trivial concurrency, retry, or distributed state-machine invariant
   - EGM acts strictly as a **hostile risk critic** on the human's chosen design—never as an autonomous ghostwriter of multi-hundred-line specs. *(In Linear, `egm:required` denotes "needs short ADR/Tech Design + flow spec + optional critic"; `egm:skip` denotes "PR Ownership Note only".)*

---

## 2. Unified EGM + Archify Lifecycle

1. **Design Placement**:
   - **Cross-repo** specs (`KMP-ChatContract` + Backend/Android) live in `KMP-ChatContract/docs/designs/<slug>.md`.
   - **Single-repo** specs live in `<repo>/docs/designs/<slug>.md`.
   - Register every design document in `<repo>/docs/README.md` (and in peer repos' `docs/README.md` if cross-repo).
2. **Design-First Flow Gate (`[PLANNED]` → `[AS-IS]`)**:
   - Before writing implementation code for any change touching a state lifecycle, failure mode, or communication flow, author or update the canonical Archify spec in `docs/architecture/specifications/flows/<name>.<type>.archify.json` (`<type>` = `sequence` | `lifecycle`) with `meta.title` and its `docs/README.md` row marked **`[PLANNED]`**.
   - **Completion Invariant (No Dangling `[PLANNED]`)**: Only after deterministic verification passes, flip `[PLANNED]` → `[AS-IS]` in both the `.archify.json` spec and `docs/README.md`, flip the design doc status to `Implemented`, and re-render interactive HTML + dual-theme PNG assets.
3. **Module Contract Invariant**:
   - Inspect `<module>/README.md` (`Interface`, `Invariants`, `Side Effects`, `Verification`) before modifying any Gradle module, and update it (plus root `README.md` and C4 Level 3 `.archify.json` if module topology changes) in the same changeset.

---

## 3. Post-Implementation Scaffolding Pruning

When flipping a design document from `Draft` / `In Review` to `Status: Implemented`:
- **Prune** transient execution scaffolding that will rot: `Detailed Implementation Plan`, `Verification Plan` step checklists, temporary migration logs, and phase-by-phase file edit lists.
- **Retain** durable architectural knowledge: `Overview`, `The Problem`, `Goals`, `Non-Goals`, `Critical User Journeys (CUJs)`, `Technical Plan (Architecture)`, `Alternatives Considered`, `Non-Functional Requirements`, and `Risks & Mitigations`.

---

## 4. Archify & Headless Chrome CLI

1. **Primary Command (Always Prefer)**:
   - `./scripts/sync-archify.sh` — auto-detects modified `.archify.json` specs, delivers interactive HTML, validates layout, and exports dark/light PNGs.
   - `./scripts/sync-archify.sh --check` — CI freshness check (enforced by `.github/workflows/ci.yml`).
2. **Manual Fallback** (only when debugging individual specs):
   ```bash
   node ~/.gemini/config/skills/archify/bin/archify.mjs deliver <type> <input.json> <output.html> --quality showcase --json
   node ~/.gemini/config/skills/archify/bin/archify.mjs check <output.html> --json
   ```
3. **Headless Chrome Resolution**: `sync-archify.sh` resolves `flatpak run --filesystem=host com.google.Chrome`, `~/.local/bin/google-chrome`, `google-chrome`, or `chromium`. If none is installed locally, interactive HTML generation still runs, while PNG export requires a Chromium/Chrome binary.

---

## 5. Ticket & Traceability Convention (Linear SSOT)

1. **Canonical ID**: Use the Linear issue key `CHAT-<num>` exclusively across all three repositories
   (`KMP-ChatContract`, `KMP-ChatBackend`, `Android-ChatApp`). Never embed manual `[P0-1]` or `(A4)` prefixes in issue
   titles.
2. **Git Branch** *(identical across all repos touched by a cross-repo issue)*: `<type>/chat-<num>-<short-slug>` (e.g.,
   `fix/chat-5-ws-cache-heartbeat`, `infra/chat-25-backend-docker`).
3. **Commit Message**: Conventional Commit + `(CHAT-<num>)` suffix, e.g.,
   `fix(chat): guard offline room cache (CHAT-5)`.
4. **Pull Request**: `[CHAT-<num>] <summary>` with `Closes CHAT-<num>` in the PR body (or `Refs CHAT-<num>` on upstream
   PRs and `Closes CHAT-<num>` on the final downstream PR).
5. **EGM Design Docs**: Include `| **Linear Ticket** | [CHAT-<num>](https://linear.app/neronguyen/issue/CHAT-<num>) |`
   in the design document metadata table.
6. **Creating an Issue**: Before creating one, read 2–3 similar existing issues and copy their fields. Every issue needs:
   - **Labels**: one governance label (`egm:skip` | `egm:required`), one or more `repo:*` labels, and one type label (`Feature` | `Improvement` | `Bug`).
   - **Milestone** (Wave), **priority**, and a description with acceptance criteria and an `Agent notes` block (governance gate, target repos).
   - Not every PR needs an issue: skip it for tiny chores (typo, dependency bump) and use a `chore:` commit without a ticket suffix. One issue = one outcome; one PR = one slice, so an issue may have several PRs (`Refs` on earlier PRs, `Closes` on the last).

---

## 6. Git & Pull Request Rules (Solo Project, Team Discipline)

1. **`main` is protected**: every change lands via branch + PR, even solo, even one-line docs. No direct commits to
   `main`.
2. **No force-push or deletion on `main`**. On your own feature branch, only `git push --force-with-lease`.
3. **CI must be green before merge**: the PR's required check is `.github/workflows/ci.yml`.
4. **Squash-merge only**: the PR title becomes the single `main` commit, so it must be a Conventional Commit with
   `(CHAT-<num>)`. Delete the branch after merge.
5. **One PR = one slice**: aim for ≤ ~400 changed lines excluding generated files/assets. Bigger means split it.
6. **Ownership Note required**: fill the 4 lines in the PR template yourself. If you can't, the slice was too big or the
   agent did too much of the thinking.
7. **Agents never**: push to or merge into `main`, force-push, rewrite published history, run `git reset --hard` /
   `git clean -fdx` / `git stash` on a dirty tree they didn't create, or commit secrets (`.env`, keystores, tokens).
   Agents may commit on feature branches; they push only when asked.
