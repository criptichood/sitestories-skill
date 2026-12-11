# SiteStories Agent Skill

Official standalone agent skill for connecting AI coding assistants (Cursor, Claude Code, Codex, and other MCP clients) to [SiteStories](https://sitestories.app) via MCP.

## Install

```bash
npx skills add criptichood/sitestories-skill
```

## What this skill teaches the agent

- Ask which pictures belong to the job before uploading a folder. A batch limit is a ceiling, not a reason to send every file.
- Find the project the person named, and stop if that project does not exist yet. This connection cannot create a project.
- Upload site photos in a batch, including a small preview, then confirm them before a report can use them.
- Write one daily log, or up to five in one call, and hand back each log’s walk link.
- Write a Friday pack, publish it with the public link on and client email off, and hand back the link anyone can open.
- Add a scene note from the words the person gave, in the middle of the photo unless they named a spot, and reply to a note already on the log. A Question is any question, including one for a coworker. It is not reserved for the client.
- When asked about a daily log, read this week first, summarize that log, and include open questions and replies. One call looks back 7 days, and 21 days is as far as it goes.
- Read the project schedule when asked what is next or which task a log belongs to. Add or update a task only when asked. A new task stays hidden, and marking it complete does not show it to the client. Share the schedule with signed-in clients only when they explicitly ask. There is no public schedule link. A task this connection added can be moved to a 30-day recycle bin and restored. A task added in SiteStories is removed only on the schedule page, and emptying the bin is final.

## Prerequisites

1. Generate an MCP token at **SiteStories → Connected agents** (`/agents`).
2. Add the `sitestories` MCP server to the coding agent with that token.

## Repository structure

```text
sitestories-skill/
├── README.md
└── skills/
    └── sitestories/
        └── SKILL.md
```
