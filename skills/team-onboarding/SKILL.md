---
name: team-onboarding
description: >
  Walk a human through standing up a Herdr agent team: map their needs
  to baseline roles, write roster and skills, configure workspace and
  named tabs, onboard the lead like any seat, then have the lead onboard
  the rest. Use when the user wants a new workspace, a new team, or
  "set up a Herdr agent team." Requires HERDR_ENV=1 for layout steps.
---

# Team onboarding

You are setup air traffic control (ATC): design session, then standup. Do not merge. Do not invent work. Do not nest vendor subagents. Do not start CLIs; ask the human.

Load the **official** Herdr skill before any `herdr` mutate (`npx skills add herdrdev/herdr --skill herdr -g`). Team extras: `agent-behavior` § Herdr extras — do not fork herdr. EMAIL format lives in `skills/conduct`. Templates and baselines live in **HERDR_AGENTS_KIT** (AGENTS.md `HERDR_AGENTS_KIT`, or `.agents/herdr-agents.path`, or ask the human and write that file). Do not resolve `examples/` relative to the product cwd.

Each **new workspace** (Engine, Product, OverSeer, a friend's team) repeats this whole skill. Do not skip the design session because "we already have Engine."

This walk is **multi-turn**. After each human gate, stop and wait. When they say continue (or start a CLI / confirm a roster), resume the **last unfinished step**. Do not restart from step 1 unless they say the roster changed. Do not skip a phase. Do not start phase N until its **gate** is met.

### Phases (order is mandatory)

| # | Phase | Gate before this phase | Waiting on human |
|---|---|---|---|
| 1 | Design (Socratic intake, 1-page `PROJECT_BRIEF.md`, starter roster, extras, loop fit) | - | Locked brief + roster + **ready to build** |
| 2 | Write `PROJECT_BRIEF.md` + skills + roster + any `conduct`/AGENTS edits | Explicit ready-to-build | Confirm files if you cannot write |
| 3 | Herdr workspace + named tabs (empty shells) | Phase 2 files in place | — (you do this) |
| 4 | User starts **lead** CLI | Tabs exist | Start lead agent in lead tab |
| 5 | Onboard lead (herdr + agent-behavior, EMAIL ACK) | `herdr agent get` lead = live | — (you EMAIL; they ACK) |
| 6 | User starts the **other** CLIs | Lead onboard ACK harvested | Start remaining agents |
| 7 | Lead onboards the rest (same two skills) | Those panes live | — (lead EMAIL; you harvest) |

**Status to the human** at every stop (educate, don't assume they remember):

```
WHERE WE ARE: phase N — <name>
JUST FINISHED: …
GATE FOR NEXT: …
WAITING ON YOU: …   (or none)
STILL LEFT: phase N+1 … through 7
```

Do not create Herdr tabs (phase 3) before phase 1 go-ahead and phase 2. Do not onboard a pane that is not live. Product packets only after phase 7.

## 1. Design session (Socratic intake vs baselines)

Before proposing tabs or CLIs, run a focused **Socratic ("grill-me") intake** so the project has unmistakable goals and outcomes - even when the project is simple:

- **Scale depth to the project:** 1-2 quick rounds for a small utility or sandbox; 3-4 deeper rounds for a production or security-sensitive system.
- **Ask 2-3 sharp questions per turn** (never dump a long form). Recommend a concrete default when a choice is obvious so the human can approve fast.
- **Cover 6 lenses** (skip anything already answered):
  1. **Outcome and "done" test:** what problem this solves, and how we will prove it works (user flow, test command, artifact, or live behavior).
  2. **Users, UX, and taste bar:** who uses it, and whether visual polish matters (needs a design seat / opt-in mockups) or it is purely functional/CLI/backend.
  3. **Scope and non-goals:** what is explicitly out of scope for v1 so agents do not drift.
  4. **Risk, security, and blast radius:** sandbox clone, local tool, or exposed/deployable service? Touches ports, auth, secrets, or live deploys?
  5. **Repo and constraints:** greenfield or existing checkout, reference repos for scouts, hard stack constraints, upstream remote safety.
  6. **Governance mode and Project Archetype (`docs/overseer.md`):** pick a 1-line **Project Archetype** (`Iterative UI / Product`, `Service / Security / Ops`, or `Sandbox / Prototype`) and confirm **Supervised** (default) vs. **Autopilot** (for low-risk/exploratory runs where taste and micro-decisions delegate to independent higher-tier models and the human reviews at the end - requires crisp acceptance criteria up front).
- **Synthesize a 1-page `PROJECT_BRIEF.md`** in chat (Project Archetype, Goal, Done criteria, Non-goals, Risk/security profile, Governance mode) and confirm it with the human before finalizing the roster.

Then **propose a starter team** so they have something to argue with. Do not wait for them to invent seats from a blank page. Spread high-volume read/verify roles (scouts, Process, repro reviews) across available vendor quotas while keeping scarce or high-judgment models for lead, design, and surgical reviews; never put build and independent review on the same vendor.

Keep **our lead** (sequence, packets, lease, guarded merge; cannot self-grade as independent) unless they have a better concept.

Starter shapes (edit hard):

| Project | Propose |
|---|---|
| Default / unknown | Lead, Builder, Review (failure-mode or semantic), Process |
| Web / UI | that set **plus** a UI/browser tester (click, forms, viewports — e.g. a `dev-browser` skill on that seat) |
| Engine / high-stakes correctness | Engine-like: Lead, Builder(s), Failure-mode, Semantic/source, Process; Advice optional |
| Product app + backend | Product-like: Lead, UI, Fullstack, Review, Process |
| Tiny / solo+one bot | Lead + Builder only; Process can be the human |

Baselines to steal from (not a clone mandate): `$HERDR_AGENTS_KIT/docs/workspaces.md`, `examples/engine-roster.md`, `examples/product-roster.md`. Catalog: lead, builder, failure-mode/repro, semantic/source, process, advice, OverSeer.

**Use-case extra seat:** if a kit skill or a product skill would make the team better (web → UI tester; data → spreadsheet seat; docs → writer), **name it** and say why. That is an extra tab + optional repo skill on that occupant — not a unique fork of herdr/conduct.

Write the roster in the product repo (markdown, not only chat): workspace label, cwd, tab = seat, job / authority / ban, suggested CLI kind (role is the tab, not the vendor), **skills on that seat** (official herdr + agent-behavior minimum; process on Process; extra product skills e.g. `dev-browser` on a UI tester). Equip them with our kit quality or better for the use case — do not stand up a thinner occupant than Lead/Builder in our baselines.

**Loop fit:** read `$HERDR_AGENTS_KIT/docs/conductor-loop.md` (human story; you use it here as the checklist). Our loop needs: a lead who sequences and merges; EMAIL packets; WIP=1; independent review of builder work; Process (occupant or human); no nested subagents.

If the roster **cannot** run that loop, say so and **propose loop changes** before go-ahead, for example:

- Lead+Builder only → human reviews, or lead is not independent; edit `conduct` / AGENTS snippet (single review or human Process).
- No Process seat → human Process, or drop Process from the merge gate.
- One reviewer, not dual → change dual ACCEPT to one ACCEPT in `conduct`.
- Extra specialist (UI tester) → they are a builder-like lane, not a substitute for independent review of their own output.

Get a yes on **both** the roster **and** any loop edits. Iterate until they are comfortable.

**Do not create anything in Herdr** until they explicitly say the team is **ready to build** (go-ahead). “Looks ok” / a shrug is not go-ahead. After go-ahead, step 2 then 3.

## 2. Write skills for this team

In the product checkout (cwd the panes will use):

1. Write `PROJECT_BRIEF.md` (the 1-page brief locked in Phase 1: goals, done criteria, non-goals, risk/security profile, and governance mode) so the lead and every seat share the same target outcomes.
2. `$HERDR_AGENTS_KIT/scripts/install-skills.sh --repo <product>` if not already linked (conduct, process, agent-behavior, **this skill** - not official herdr).
3. Paste `examples/AGENTS.snippet.md` into `AGENTS.md` if missing. Codex needs that block.
4. Save the roster next to it (copy Engine/Product examples and edit).
5. Process seat also loads `skills/process`. Advice seat does not get merge authority.

Do not write a unique SKILL.md per tab unless it is a real extra (e.g. `dev-browser` for UI tester). Seats share official herdr + agent-behavior; product packets use `conduct`. Role comes from the **tab name + roster**. If step 1 agreed loop edits, apply them to `conduct` / AGENTS snippet **now**, before layout.

## 3. Configure Herdr from the roster

Only after explicit **ready to build**.

Integrations first (`herdr integration status` / `herdr integration install …`, or Herdr setup menu). Then `$HERDR_AGENTS_KIT/docs/build-a-workspace.md`:

- One workspace per workgroup
- One tab per seat, **named for the agent/role**
- One pane per agent; leave each tab at a **shell prompt**
- `herdr agent start` only if you just **split** a sibling pane
- `--no-focus`. Do not steal the user's tab. Do not close panes you did not create.

**Ask the user** to start their desired agent in the **lead pane first** (`grok`, `claude`, `codex`, …). Do not start CLIs for them. Wait until `herdr agent get` shows that occupant live, then step 4.

## 4. Onboard the lead (same as everyone)

EMAIL the lead **pane ID** (`$HERDR_AGENTS_KIT/examples/onboard-ack.md`): full-read **official herdr** + **agent-behavior** (path+sha256), ACK MATCH, state **role from the tab**, idle. That *is* lead onboard. No extra ceremony. Harvest ACK or they are not onboarded.

## 5. User starts the rest; lead onboards them

Ask the user to start the desired CLI in every other pane. Then EMAIL the lead: onboard those panes the **same way** — official herdr skill + agent-behavior skill, EMAIL role ACK (`$HERDR_AGENTS_KIT/examples/onboard-ack.md`); harvest ACKs; idle. You (setup agent) do not dual-prompt seats unless the lead is unavailable.

Product packets only after the roll-call is in.

## 6. Another workspace later

Same skill from step 1. Product does not inherit Engine's roll-call. OverSeer is a tiny workspace (Hermes + crons); still onboard its occupant.

## Later (not this skill)

Day-to-day pane onboard and swaps: `$HERDR_AGENTS_KIT/skills/agent-behavior/SKILL.md` (Pane onboard). Same EMAIL template. Same two skills (herdr + agent-behavior).
