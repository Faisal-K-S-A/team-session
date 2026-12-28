# team-session

A shared version of `project-session`. Start with one project overview (`MAIN`), then read a separate current file for each requested task or phase. A teammate needs the latest project files, not the previous chat.

## Install

For a runtime that reads `~/.agents/skills`, clone this repository once per machine:

```sh
git clone https://github.com/Faisal-K-S-A/team-session.git ~/.agents/skills/team-session
```

Reload skills or start a new session. The examples use Pi's `/skill:` syntax. In other clients, invoke `team-session` with the same arguments. See [the skill instructions](SKILL.md).

## Start every conversation with project context

Run this once **inside the project**:

```text
/skill:team-session init
```

This creates `handoffs/MAIN.md` or reuses the project's designated primary handoff. It adds a startup rule to the project's instructions (normally `AGENTS.md`) without replacing existing rules. Share both files with the team. MAIN explains the project, where to begin, which rules apply, the current phase and what comes next.

Open a fresh chat in the project. Clients that load these instructions should show `Reading: MAIN — handoffs/MAIN.md` before project work. A skill alone cannot listen for new chats. If the notice is missing, check that the client loads the project instructions or start manually:

```text
/skill:team-session
```

With no ID, the assistant reads MAIN and the required project guidance, not individual task files. With `start CAR`, it also reads `handoffs/CAR.md`. A typo prompts for correction. Existing task files still work before setup.

## What belongs in MAIN?

A fully static overview goes stale. Rewriting it every chat risks changing instructions and overwriting another contributor's work. Instead, one file has two sections with different rules:

```markdown
## Start here
Purpose: Build an electric car.
Always: docs/safety.md — approval requirements.
When testing: docs/bench.md — test procedure.
Road testing requires QA approval.

## Project status
Phase: Prototype. Frame accepted per docs/frame-report.md.
Active: CAR — assembly; BRAKES — pressure testing.
Shared blocker: Road review awaits a passing brake test.
Next: Review the brake report before scheduling the road review.
```

**Start here** changes only on a specific user request, such as “Add `docs/wiring.md` to required reading for electrical work.” A normal save, including `update MAIN`, leaves those instructions intact. Project rules still take priority.

**Project status** changes on a save only when a shared fact changes. A task entering or leaving active work, an approved phase change, a new project priority or a shared blocker qualifies. Routine progress stays in the task file. A conflict leaves the affected file unsaved; the reply tells you which updates still need attention.

## Daily workflow

1. Start a chat. With no task selected, get the project direction, active IDs, blockers and next action.
2. Resume a task with `/skill:team-session start BRAKES`. The assistant reads the safety and bench guidance and the brake record, not the assembly record.
3. Work normally. Use `/skill:team-session close` to save the selected task. `update` works the same way without ending the session. If the brake test blocks the road review, the same save updates the shared blocker. When a verified retest clears it, the next save removes that blocker, not the QA requirement.

`new` selects the created task. Selecting another task replaces the previous selection. `start` without IDs clears it. With no task selected, `close` and `update` target project status only. Use `/skill:team-session update MAIN` to save a project decision without losing your task selection. For a deliberately task-only save, explicitly say “leave MAIN unchanged.”

## Hand a task to a teammate

Run these in the **project**, not the skill repository. Include progress in the request or use facts already established in the conversation.

```text
/skill:team-session new CAR Car assembly
/skill:team-session new BRAKES Brake testing
/skill:team-session update CAR Frame fit passed. Wheel inspection depends on BRAKES.
/skill:team-session close CAR BRAKES Wheels fitted. Brake pressure test failed at 40 bar.
```

This saves `handoffs/CAR.md` and `handoffs/BRAKES.md` separately. The frame result stays in `CAR` even when later chats only discuss wheels. The failed test belongs in `BRAKES`; only its shared impact belongs in MAIN. Each save reports the affected IDs, MAIN status and a command to continue.

Share those project files through your normal team workflow. The skill does not sync files, listen for chat events or publish your records. Use `update` or `close` explicitly. If two people edit the same task in separate checkouts, reconcile their changes before continuing.

A teammate with the latest files can start a new conversation:

```text
/skill:team-session start CAR BRAKES
/skill:team-session update BRAKES Seal replaced. Retest pending.
```

`start` shows which files are being read without changing them. `update` can also be the first request. Use `/skill:team-session list` to find a forgotten ID. Numbers work too: `007` and `7` are distinct IDs.
