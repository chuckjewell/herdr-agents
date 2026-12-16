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
