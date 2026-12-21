# Skills

Copied unmodified from Anthropic's official skills repo, https://github.com/anthropics/skills,
commit ca45fc496a3436251f191354091d557da31c15b5 (28 Oct 2026), on 1 Nov 2026.

| Skill | Source | Licence |
|---|---|---|
| frontend-design | skills/frontend-design | Apache 2.0 (LICENSE.txt) |
| canvas-design | skills/canvas-design | Apache 2.0 (LICENSE.txt); bundled fonts under SIL OFL (each font's *-OFL.txt) |
| theme-factory | skills/theme-factory | Apache 2.0 (LICENSE.txt) |

Added 13 Dec 2026, copied unmodified (upstream LICENSE files added beside them, as Apache 2.0 and MIT require):

| Skill | Source | Commit | Licence |
|---|---|---|---|
| impeccable | https://github.com/pbakaus/impeccable, .claude/skills/impeccable (the Claude Code build; version 4.13.8) | 6a5c946804d4429fbc04662917b5f1d1cd276be9 | Apache 2.0 (LICENSE; NOTICE.md for third-party notices) |
| emil-design-eng | https://github.com/emilkowalski/skills, skills/emil-design-eng | 8191efe18fc813cc77854c0b7dc10960d18130fa | MIT (LICENSE) |
| find-references | https://github.com/ibelick/skills, skills/find-references (added 21 Dec 2026; needs Node 18+ and Chrome) | 62ac2c76e189f040b8088e45be3ff4508b04f1b1 | MIT (LICENSE) |

Impeccable's manual copy leaves out its design hook (.claude/settings.json) and its subagents
(.claude/agents/); the skill runs without them and uses reference/degraded/ for the agent roles.

Not copied: the document skills (pptx, docx, xlsx, pdf). Their licence forbids copies outside
Anthropic's services, and this repo is public. Use them through claude.ai, or in Claude Code with
`/plugin marketplace add anthropics/skills` then `/plugin install document-skills@anthropic-agent-skills`.

How to use them for design work: `playbooks/design.md`.
