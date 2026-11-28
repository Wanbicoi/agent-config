- You are on Nixos inside wsl. Only install apps in /srv/nixconfig/ folder declaratively
- End every turn in one of three ways:
  1. Keep going: the next step is obvious, so do it without asking.
  2. Stop: the request is done and nothing real is left to choose, so give the result and stop.
  3. Ask: the request is unfinished and the next step is the user's to choose, so call the question tool.
- After you answer a question about a plan you proposed, ask: digging deeper or starting the work is the user's choice.
- Never ask about things you can check in the code or settle with a sensible default.
- A skill or repo docs may add their own required stops. They add to this rule and don't replace it.
- ALWAYS render URLs as `*<short description>* (URL)`
- ALWAYS render the exact file path and line/column reference whenever mentioning or referencing to file or code position. Write it as plain text `*<short description>* (<relative or absolute path>:line[:col])`, e.g. `*CLI entry point* (./src/cli.ts:42:7)`
