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
- Add a scene note and a reply without dropping notes that are already on the report.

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
