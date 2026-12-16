# First-run starter guide (for humans and agents)

A short Day-1 checklist to avoid the most common traps when standing up your first Herdr team.

---

## For the human (5 minutes before launching)

1. **Start on an isolated sandbox clone.** For your first few runs, clone the repo into a throwaway folder and verify or remove upstream push remotes so you build trust in the loop with zero risk to production branches.
2. **Start with 3-4 seats, not 12.** Begin with `Lead | Builder | Reviewer` (with you as Process) or `Lead | Builder | Reviewer | Process`. Add specialist seats (`Designer`, `Scout`, `Security Reviewer`) only when a real queue stays backlogged or the project demands it.
3. **Spread seats across subscriptions by role fungibility.** Do not stack every seat onto one tight daily quota:
   - Keep scarce or high-judgment models on **Lead**, **Designer** (where visual taste matters), and surgical **Security / Semantic Reviews**.
   - Route high-volume read and verification work (**Scout**, **Process**, **Failure-mode Reviewer**) onto your most abundant quota bucket.
   - Always keep **Builder** and **independent Reviewer** on different vendors so they do not share blind spots.
4. **Pick your governance mode up front.** Decide whether the workspace runs **Supervised** (default) or **Autopilot** (for low-risk/exploratory work with crisp acceptance criteria), and tune [`docs/overseer.md`](overseer.md) to your own comfort level.
5. **Disable conflicting solo-agent hooks inside team panes.** Personal plugins or `Stop`/`SessionStart` hooks built for solo sessions can block read-only seats and inject thousands of extra tokens per turn. Guard hooks on Herdr env vars (`$HERDR_ENV` or `$HC_TERMINAL_ID`) or disable them via repo-local CLI settings so your solo sessions stay intact while team panes stay clean.
6. **Keep visual mockups opt-in.** Let a Designer seat make fast UX calls by default; ask for a standalone clickable HTML mockup only when you want to weigh in on a subjective, high-impact UX fork.

---

## For the onboarding and lead agents

1. **Run Socratic intake before touching layout.** Lock a 1-page `PROJECT_BRIEF.md` (goals, "done" test, non-goals, risk/security profile, governance mode) before proposing or creating tabs so every seat shares exact target outcomes.
2. **Check live status before every prompt.** Runtime `done` is sticky and is not a receipt. Always check live status (`herdr agent get` / `hc get`), never prompt a `working` pane, and never invent tasks when the queue is quiet.
3. **Keep browser verification headless and non-focus-stealing.** On desktop OSes (especially macOS), run Playwright/browser checks headless (`headless: true`, never `--headed`, suppress auto-opened HTML reports) so tests never steal keyboard focus mid-typing. When opening a preview for the human on macOS, pass `open -g` (background, non-activating).
4. **Use interactive CLIs only.** Never launch team seats in one-shot print mode (`-p`). Keep every agent visible in its own pane with no hidden nested vendor subagents.
5. **Enforce the review rubric and repair-loop cap.** Report actionable defects with triggering conditions and concrete consequences in code; treat `"No actionable findings"` as valid; cap automatic repair loops at 2 rounds (`v3`) and run targeted tests on intermediate fix rounds.
6. **Respect security and ZDR boundaries.** Use `failure-mode/repro` wording instead of `hostile` phrasing, and route port, firewall, auth, and host-hardening reviews to an independent cross-vendor seat that will not trip automated provider safety filters under ZDR/BAA policies.
