---
name: pane-ref
description: Spawn a second agent (terminal or ACP, any program) that investigates another pane-ade pane, such as an agent pane with a render bug.
disable-model-invocation: true
---

# Pane ref

Hand a **target** pane's evidence to a fresh agent in a new pane. Drive pane-ade through `pane-ade-ctl`; read it first if you have not. Work from what pane-ade holds, which is the same for every agent; an agent's own history files are an extra.

## 1. Pin the target

Done when you hold one pane id, its `type`, and its `config` (`agent` or `backend`, `cwd`, `session`).

`pane-ade ctl call pane.list` lists panes. The target is the one the user names; with no name, show the candidates (id, type, agent or backend command, `cwd`, `createdAt`) and ask. Your own pane (`PANE_ADE_PANE_ID`) is never the target.

## 2. Gather evidence

Done when you hold a snapshot file, and a session id or a note that none exists.

- **ACP target:** `pane-ade ctl call acp.snapshot '{"paneId":"<id>"}'` saved to a file under `/tmp` is what pane-ade holds for the chat, whatever the agent. A render bug lives between this data and what the pane drew, so the snapshot is the evidence.
- **Terminal target:** `terminal.start` on the pane id returns its scrollback (raw, escape codes included).
- **Session id:** `status.sessionId` in the ACP snapshot is the live one. `config.session` only seeds the first start and can name an older session. A live agent also knows its own ids: ask it to run `env | grep -iE 'pane_ade|session'`; the variable names differ per agent.
- **Agent history file:** optional extra. Look for the session id under that agent's own folder in `~` (`grep -rl <session> ~/.<agent>*`). Skip when nothing matches.

## 3. Spawn the investigator

Done when `pane.list` shows the new pane and it is running.

- **Placement:** `pane.split` beside the target (`dir: "vertical"`), or `pane.create` with `tabOf`.
- **Terminal agent:** `pane.create` type `terminal`, `config.argv` runs without a shell, e.g. `["<agent-cli>", "<prompt>"]`.
- **ACP agent:** `pane.create` type `acp` with `config.cwd`, plus `config.agent` or `config.backend` to choose the program. Then `acp.open '{"workspaceId":"<ws>","paneId":"<new>"}'` starts its session (a snapshot is `null` until then), and `acp.prompt '{"paneId":"<new>","text":"<prompt>","mentions":[],"images":[]}'` sends the prompt; `mentions` and `images` are required even when empty. Build the JSON with `bun -e 'console.log(JSON.stringify({...}))'` so quotes in the prompt survive.
- **Prompt** carries the target pane id, session id, snapshot path, history file if found, repo cwd, and the symptom in the user's words. Point at the paths rather than pasting the data.

## 4. Report

State the new pane id, the target pane id, and the evidence paths. Name anything missing or guessed.
