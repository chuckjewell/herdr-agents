# Running this workflow on Herdr v1.0.x (`herdr-app` + `hc`)

This page is for humans and agents running **Herdr v1.0.x** (the desktop app `Herdr.app` / `herdr-app` plus the persistent terminal runtime `Herdr Core.app` / `hc`).

The governance in this repo (named roles, WIP=1, EMAIL packets, independent review, sha256 receipts, Process closeout) stays identical. Only the layout and terminal commands changed from the older classic `herdr` TUI CLI.

---

## 1. Official manuals (do not fork them)

In Herdr v1.0.x, the official agent manuals ship directly inside the CLIs. Have every seat read them on onboard instead of installing an older third-party skill:

```bash
hc --skill
herdr-app --skill
```

Keep team rules (`conduct`, `process`, `agent-behavior`, `team-onboarding`) separate so upstream updates stay clean.

---

## 2. Command translation: classic `herdr` -> Herdr v1.0.x

| Concept | Classic `herdr` TUI | Herdr v1.0.x (`hc` + `herdr-app`) |
|---|---|---|
| Official agent manuals | `npx skills add herdrdev/herdr --skill herdr -g` | `hc --skill` and `herdr-app --skill` |
| Your terminal address | `$HERDR_ENV=1` / pane ID (`w1:pD`) | `$HC_TERMINAL_ID` (terminal ID `t7` or name) |
| Create workspace / space | `herdr workspace create --cwd ... --label ... --no-focus` | `herdr-app do space.new --name ... --folder ... --focus false` |
| Create tab | `herdr tab create --workspace ... --label ... --no-focus` | `herdr-app do tab.new --name ... --focus false` |
| Split pane | `herdr pane split --pane ... --direction right` | `herdr-app do pane.split --direction right --pane <id>` |
| List layout / panes | `herdr workspace list` / `herdr tab list` | `herdr-app ls` / `herdr-app status` |
| Start / delegate agent | `herdr agent start` | `hc run --bg --name <role> --cwd <dir> <template_or_cmd> "<task>"` |
| Prompt / message seat | `herdr agent prompt <pane> "..."` | `hc send <t> "..."` (or `hc send --wait <t> "..."`) |
| Check live seat status | `herdr agent get <pane>` | `hc get <t>` / `hc ls` |
| Wait without polling | `herdr agent wait` | `hc wait <t>` / `hc wait --children all` / `hc wait --children any` |
| Read screen and history | `herdr pane read` | `hc read --lines 100 <t>` (`--lines 0` for visible screen only) |
| Stop current turn | *(Ctrl+C)* | `hc interrupt <t>` (stops turn, keeps process alive) |
| Detach from CLI attach | `Ctrl+B q` | `Ctrl+\` (when attached via `hc attach <t>`) |
| Agent status tracking | `herdr integration install ...` | Built-in OSC 7501 status reporting in `herdr-core` |

---

## 3. Operational scars for v1.0.x

Save yourself hours on Day 1 by following these six rules:

1. **Terminal ID is not a pane ID.** Use `$HC_TERMINAL_ID` or a live `hc` terminal ID/name (`t7`, `review`) with `hc` commands - never a tab label. Use space/tab/pane IDs from `herdr-app ls` with `herdr-app do`.
2. **Always launch `codex --no-daemon` inside `hc`.** Without `--no-daemon`, Codex executes shell commands outside `hc`'s managed terminal tracking.
3. **Interactive CLIs only.** Launch agent CLIs interactively (`claude`, `codex --no-daemon`, `grok`, `gemini`, `agy`, etc.) - never one-shot print flags (`-p` / `--print`). Seats stay alive so leads and humans can watch, steer, and send follow-up turns.
4. **Verify `first_message.sent` on `hc run` launches with an initial task.** If startup stalls on a trust prompt or slow boot, `hc get <t>` records `first_message: {sent: false, reason}`. Run `hc read <t>` to resolve the screen before sending - never resend blindly.
5. **One `hc wait` per tool call, never shell loops.** Child messages arrive only after the lead's tool call ends; looping `hc wait` inside a single shell command hides reports.
6. **macOS privacy permissions belong to `Herdr Core.app`, not `Herdr.app`.** If a terminal lacks folder or automation access on macOS, check System Settings -> Privacy & Security for `Herdr Core`. Also never restart the user's `hc` server or `Herdr.app` unless explicitly asked - it affects every live terminal.
7. **Never run bare `herdr-app` from an agent to inspect state.** Always use `herdr-app ls` or `herdr-app status`.

---

## 4. Optional role templates (`hc templates`)

Herdr Core (`hc`) supports reusable role templates under `~/.config/herdr-core/templates/*.md` (frontmatter `name`, `description`, `command`, followed by the role system instructions). Keeping one template per role (`lead`, `builder`, `reviewer`, `reviewer-security`, `designer`, `scout`, `process`) lets you spin up consistent seats with a single `hc run --bg --name <role> <template>` command while swapping providers cleanly whenever needed.

---

## 5. Optional visual companion: 123 Dispatch

If you want a high-level visual board of active handoffs, live seats, and completed passes without reading raw EMAIL terminal dumps, see [123 Dispatch](https://github.com/localgit/123-dispatch) (also indexed at [herdr.dev/layouts/localgit/123-dispatch](https://herdr.dev/layouts/localgit/123-dispatch)). It is a Herdr v1.0.x layout and Mission Control panel that pairs directly with this workflow via a lightweight `artifacts/board.json` summary updated by the lead.
