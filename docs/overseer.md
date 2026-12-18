# OverSeer boundary playbook

This page is a starting policy for an **OverSeer** - either a Hermes cron watchdog or an interactive control-room thread in any agent harness driving Herdr commands (Claude Code, Codex, Antigravity, Grok, Cursor, and so on).

> **Make it yours:** This boundary table is a baseline, not a fixed mandate. Adjust what is auto-greenlit, escalated, or bypassed to match your own comfort and risk tolerance.

OverSeer does not own PRs, does not grade code, and does not merge. Its job is to keep lanes moving within your rules and surface only real decisions.

---

## 1. Auto-greenlight *(handle and summarize in 1 line)*

- **Next phase inside an approved plan:** answer a lead's *"ready for next phase / next packet?"* when the work stays inside the agreed plan or `PROJECT_BRIEF.md`.
- **Discovery and verification passes:** greenlight scouts, reviewers, Process, and local headless test runs at exact git pins.
- **Status sweeps:** inspect live pane states, receipts, and open queues, and nudge an idle lead when a completed receipt is waiting unharvested.
- **Day-to-day pane onboard:** instruct a lead to onboard a pane after the human swaps or restarts a CLI (same role, no team reset).
- **Clear-defect repair loops (capped):** let a lead dispatch bounded fix packets when a reviewer reports an actionable defect inside the existing design, up to the repair-loop cap (default: 2 repair rounds).
- **Local guarded merges (optional - adjust to your comfort):** allow a lead to merge a reviewed tip (`--match-head-commit`) onto a **local** dev branch once required review and Process receipts are green. Never push upstream.

---

## 2. Always escalate to the human *(default mode)*

Pause only the affected lane and present **2-3 options with a recommended pick first** for:

- **UX and taste forks:** visual direction, layout or interaction choices, copy/tone, or deciding whether to request an opt-in visual mockup.
- **Scope or architecture shifts:** adding or cutting features, changing data contracts, or deviating from `PROJECT_BRIEF.md`.
- **Security, auth, ports, and hardening judgment calls:** opening ports, changing auth/permissions/firewall/ZDR boundaries, or deciding whether to fix vs. accept a security finding.
- **External or irreversible actions:** `git push` to upstream/remote, deployments or rollouts, live host/server config changes, destructive deletes, or spend/subscription changes.
- **`blocked` panes and policy `HOLD`s:** any pane blocked on a human prompt, or any `HOLD_WITH_EXACT_UNBLOCK` that requires a product or policy decision.
- **Repair-loop circuit-breaker trips:** when a slice hits the repair-round cap, forces a refactor outside the bug's blast radius, or stalls on synthetic low-severity edge cases.
- **Quota or rate-limit thresholds:** when a provider approaches a usage cap or hits a rate limit - pause before exhausting the bucket and recommend a cross-vendor fallback.

---

## 3. Opt-in Autopilot bypass *(explicit human request only - tunable)*

For low-risk, exploratory, or sandbox projects where the human wants the team to work all the way through to completion and review the result at the end:

- **Prerequisite:** clear, agreed outcomes and acceptance criteria in `PROJECT_BRIEF.md` before turning Autopilot on.
- **What may be delegated instead of pausing for the human (adjust to your comfort):**
  - **UX and taste forks** -> delegate to a dedicated design seat or strong frontend model to make the call directly.
  - **Local architecture, micro-scope, or non-security `HOLD` trade-offs** -> delegate to an **independent higher-tier model** (never self-approved by the builder who hit the fork).
  - **Actionable security findings** -> route to a fix packet rather than waiving them silently.
  - **Circuit-breaker trips** -> still trip on Autopilot; delegate the ship-vs-revert-vs-final-round decision to an independent higher-tier model and log it.
- **What never bypasses the human (even on Autopilot):**
  - Any **external or irreversible action** (`git push`, deploys, host/network mutations, destructive deletes, spend changes).
  - Waiving an unresolved security finding on anything exposed or deployable.
  - Human-only `blocked` prompts (permissions, login, trust dialogs) and quota exhaustion warnings.
  - All **Hard bans** below.
- **Delegated Decision Log:** include a short bulleted log of every delegated decision (`decision | decided by | rationale`) in the final handoff summary so the human can review the finished build quickly and refactor anything they want changed.

---

## 4. Hard bans *(never do, even if a seat asks)*

- Never stop or restart Herdr, never interrupt or reset a `working` pane, and never force past a permission prompt.
- Never manufacture filler tasks just because a pane is idle.
- Never waive independent review or permit **same-vendor build + review**.
- Never silently rewrite written team law (`conduct`, `process`, `ROSTER.md`, `AGENTS.md`) without explicit human approval.

---

## 5. Low-noise reporting format

- **Routine pulse (nothing needs you):** 3-5 lines max - Workspace, phase, active/done passes, notable quota or alerts, next milestone.
- **Escalation (needs your call):** What happened, why it needs you, and 2-3 options (recommended pick first) so the human can reply `"Option 1"`, `"Go"`, or `"Hold"`.
- **Autopilot finish:** Outcome summary, verification receipts (Review / Process), Delegated Decision Log, and suggested refactors (if any).

---

## 6. Keeping OverSeer sharp across long campaigns (3-layer persistence)

Long-running OverSeer threads rarely drift because the model got weaker. They drift because rules read once in chat history get compressed during compaction, while wall-clock timers ("re-read every 2 hours") nag idle sessions and miss fast sprints.

Use a **3-layer persistence pattern** that works in any agent harness:

### Layer 1: Always-on root rules *(survive compaction automatically)*
Put your OverSeer boundaries and causal lessons (`OVERSEER.md` + `LESSONS.md`) into your harness's **auto-loaded workspace rules file** instead of pasting them into chat once. Rules loaded in the system/rules layer survive compactions, restarts, and fresh threads automatically.

| Harness | Where to wire Layer 1 |
|---|---|
| **Claude Code** | Root `CLAUDE.md` (using `@OVERSEER.md` imports) or `.claude/rules/*.md` |
| **Codex** | Root `AGENTS.md` (loaded automatically from repo root to cwd) |
| **Antigravity (`agy`)** | Root `AGENTS.md` or `GEMINI.md` (supports `@[OVERSEER.md](OVERSEER.md)` includes) |
| **Cursor** | `.cursor/rules/*.mdc` (`alwaysApply: true`) or root `AGENTS.md` |
| **Hermes** | OverSeer system prompt / workspace instructions pointing at `OVERSEER.md` + `LESSONS.md` |

### Layer 2: Activity-based recency anchor *(trigger on steps or compaction, not hours)*
Even with always-on rules at the top of context, 100+ turns create "lost in the middle" fade. Use a lightweight lifecycle hook triggered by **trajectory depth or compaction** (never idle wall-clock time, and always guarded to skip child Herdr panes via `$HERDR_ENV` / `$HC_TERMINAL_ID`) to inject a short 4-line recency reminder at the **bottom** of context (peak attention weight):

- **Claude Code:** `.claude/settings.json` `UserPromptSubmit` hook (step/turn counter) or `SessionStart` with `"matcher": "compact"` (re-injects crisp rules immediately after every compaction).
- **Antigravity (`agy`):** `.agents/hooks.json` `PreInvocation` hook firing once per 60-step bucket at turn start (`invocationNum == 0`).
- **Codex:** `hooks.json` turn hook guarded on `[ -z "${HC_TERMINAL_ID:-}" ]` / `[ -z "${HERDR_ENV:-}" ]`.
- **No-hook fallback:** add a 1-line rule in `AGENTS.md` / `CLAUDE.md` instructing OverSeer to re-verify `OVERSEER.md` at every `WIP=0` phase boundary.

### Layer 3: Natural stopping-point rotation *(never interrupt mid-task)*
Always-on rules and recency anchors keep policy sharp, but they do not clear stale chatter from the middle of a marathon thread. Once Layer 2 crosses a deep threshold (for example, `120+` steps or `2+` compactions):

1. Do **not** interrupt mid-feature or mid-thought.
2. Wait for the **next natural stopping point** (`WIP=0`, a shipped release, or a phase/stage boundary).
3. Append a 1-line heads-up recommending `/compact` (to continue in-thread) or starting a **fresh OverSeer thread** (offering to flush new reusable lessons into `LESSONS.md` and generate a 5-line handoff prompt first).

---

## 7. Session refresh cadence and visible parallelism

- **Within the same feature or repair loop (`v1` -> `v2`):** stay warm. Never reset seats mid-feature or between consecutive slices of the same change (avoids the "goldfish re-read" tax). Keep skill updates in place via `path + sha256` `MATCH` ACK.
- **Between distinct features or PRs (`WIP=0` after merge):** lean **fresh** for Builders and Reviewers once context has grown big (even after 1 heavy feature or a messy `v3` repair loop). A fresh no-context seat with a tight EMAIL packet (`SURFACE` paths + `PROJECT_BRIEF.md` + scout receipt) is often sharper than a bloated context carrying earlier features.
- **Lead and OverSeer:** stay warm across features (short receipts keep context light) and rotate at `WIP=0` on a major epic shift, `2+` compactions, or visible rot (rule drift, ghost references to already-fixed branches, or spinning).
- **Visible parallelism (never hidden nested subagents):** when a lead needs parallel non-overlapping workers, spawn visible role-defined tabs or a temporary multi-pane swarm inside one tab, then close them after harvesting receipts. Every worker keeps its own live activity indicator in Herdr's sidebar so nothing gets stuck silently.

---

## 8. Project archetypes and OverSeer judgment heuristics *(tunable)*

Tag each workspace with a 1-line **Project Archetype** in `PROJECT_BRIEF.md` during Phase 1 intake so OverSeer calibrates rigor, refresh cadence, and team shape without rigid boilerplate:

- **`Iterative UI / Product`:** keep Builder and Designer warm across tightly related polish passes in the same frontend files (preserves visual rhythm and styling habits); keep Reviewer fresh between distinct features; stay lean (3-4 seats).
- **`Service / Security / Ops`:** lean fresh for Builder and Reviewer on subsystem switches; require an independent cross-vendor security review as a pre-deploy gate; stay strictly **Supervised** on ports, auth, secrets, and deploys.
- **`Sandbox / Prototype`:** opt-in **Autopilot** with clear upfront outcomes and a Delegated Decision Log; minimal seats (`Lead | Builder | Reviewer`); optimize for a reviewable 80-90% build first, then refactor after human taste review.

**Judgment heuristics** *(adjust to your comfort; OverSeer states a 1-line rationale when calling a shot)*:
1. **Warm vs. Fresh:** keep warm when the next pass touches the same files/visual system and the seat is healthy (`<2` compactions, no drift, no messy `v3` loop). Go fresh for Reviewers starting a new PR, Builders switching subsystems, or any seat hitting `2+` compactions, a messy `v3` loop, or visible rot.
2. **Single Builder vs. Visible Swarm:** default to 1 Builder (zero coordination tax on normal 1-5 file features). Spin up a visible multi-pane swarm only when there are 2+ genuinely disjoint file surfaces where running sequentially would clearly drag.
3. **Full Rigor vs. Fast Track:** use full rigor (dual/security review + Process + full test suite) on deploys, auth/ports, and data migrations. Use fast track (targeted tests + 1 independent review, human demo at the end) on prototypes and low-risk polish.
