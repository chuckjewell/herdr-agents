# How to run team-onboarding

This page is what **you** paste to an agent. Use the same class of model you want for the lead. This is planning / air traffic control (ATC).

It is **not one paste and done.** You will talk to it several times. That is the design.

**Team makeup is a conversation.** It should start with a short Socratic intake (2-3 sharp questions per turn) to lock clear outcomes, "done" criteria, non-goals, risk/security surface, and governance mode (Supervised default vs. opt-in Autopilot per `docs/overseer.md`) into a 1-page `PROJECT_BRIEF.md`. Then it **proposes a starter roster** (and an extra seat/skill if it helps - e.g. UI tester + `dev-browser` on a web app), equips seats at kit quality or better, and checks the roster against **our loop**. If the team cannot dual-review / Process / WIP=1, it should **propose loop changes** (`conduct` / AGENTS) and get your yes. Do not let it create Herdr tabs until you explicitly say the team is **ready to build**.

1. Open a pane in Herdr (or an interactive OverSeer thread in any agent harness driving Herdr commands - Claude Code, Codex, Antigravity, Grok, Cursor, and so on).
2. Official Herdr skill already installed (`npx skills add herdrdev/herdr --skill herdr -g`). Team extras are in agent-behavior, not a herdr fork.
3. Paste (edit the kit path):

```
Read $HERDR_AGENTS_KIT/skills/team-onboarding/SKILL.md and $HERDR_AGENTS_KIT/docs/overseer.md (or <kit>/...) and run first-time team standup.

Start with Phase 1 Socratic intake (2-3 sharp questions per turn, scaled to project complexity, recommending defaults where obvious) until we lock a 1-page PROJECT_BRIEF.md (goals, done criteria, non-goals, risk/security profile, and Supervised vs. Autopilot governance mode). Then propose a starter roster vs the kit baselines, write PROJECT_BRIEF.md / roster / skills, configure Herdr, and ask me to start the lead CLI then the rest. Onboard the lead with official herdr + agent-behavior (EMAIL role ACK), then have the lead onboard every other pane with those same two skills. Do not start CLIs for me. Do not merge. After each gate, wait for me; when I reply, continue from the last unfinished step.
```

4. Work the roster with it until you are comfortable. Say the team is **ready to build** before it creates Herdr tabs.
5. When it asks, start the **lead** CLI in the lead tab. Tell it the pane is live. It onboards the lead.
6. When it asks, start the other CLIs. Tell it those panes are live. It tells the lead to onboard them.

It should tell you **where you are**, what just finished, and what is still left after every stop.

**If it stops mid-walk** (layout done, then idle; or context compact), paste:

```
Continue team-onboarding from the last unfinished step. Do not restart the design session unless the roster changed.
```

Name the step if you know it (`continue from step 5 — other panes are live`).

New workspace later: same first paste. Day-to-day swap: tell the **lead** to use agent-behavior Pane onboard, not this skill.
