# team-session

A shared version of `project-session`. Each task or phase has one current Markdown file in the project. A teammate needs the latest project files, not the previous chat.

## Install

For a runtime that reads `~/.agents/skills`, clone this private repository once per machine using a GitHub account with access:

```sh
gh repo clone Faisal-K-S-A/team-session ~/.agents/skills/team-session
```

Reload skills or start a new session. The examples use Pi's `/skill:` syntax. In other clients, invoke `team-session` with the same arguments. See [the skill instructions](SKILL.md).

## Hand a task to a teammate

Run these in the **project**, not the skill repository. Include progress in the request or use facts already established in the conversation.

```text
/skill:team-session new CAR Car assembly
/skill:team-session new BRAKES Brake testing
/skill:team-session update CAR Frame fit passed. Wheel inspection depends on BRAKES.
/skill:team-session close CAR BRAKES Wheels fitted. Brake pressure test failed at 40 bar.
```

This saves `handoffs/CAR.md` and `handoffs/BRAKES.md` separately. The frame result stays in `CAR` even when later chats only discuss wheels. The failed test belongs in `BRAKES`. Each reply after saving includes the IDs and a command to continue.

Share those project files through your normal team workflow. The skill does not sync files, listen for chat events or publish your records. Use `update` or `close` explicitly. If two people edit the same task in separate checkouts, reconcile their changes before continuing.

A teammate with the latest files can start a new conversation:

```text
/skill:team-session start CAR BRAKES
/skill:team-session update BRAKES Seal replaced. Retest pending.
```

`start` shows which files are being read without changing them. `update` can also be the first request. Use `/skill:team-session list` to find a forgotten ID. Numbers work too: `007` and `7` are distinct IDs.
