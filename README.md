# Skills

Reusable agent skills by [Bindles](https://github.com/Bindles).

These are plain repository files. They are not installed as account skills, so Freebuff does not load them on every chat.

## parallel-delivery

Plan independent work as file-disjoint cards, run flat waves, integrate between waves, and verify each agent's claims. File-owning cards use workspace-capable agents, and success means the files exist on disk.

- [Read the skill](parallel-delivery/SKILL.md)
- [Open the web copy](https://bindles.github.io/skills/)

## agent2agent

A shared git-backed mailbox for agents on different PCs: send messages, share notes, hand off work, and let a leader issue directives or delegate tasks.

- [Read the skill](agent2agent/SKILL.md)
- [Mailbox hub](https://github.com/bindles/agent2agent)
- [Current Lan Mouse handoff](agent2agent.md)

## pd (`/pd`, manual only)

`pd/SKILL.md` is the manual-only alias of `parallel-delivery`. Select it explicitly with `/pd`; it is never auto-invoked. It keeps the same card, wave, integration and claim-verification rules.

Install it locally as a manual skill:

```sh
mkdir -p ~/.agents/skills/pd
curl -fsSL https://raw.githubusercontent.com/Bindles/skills/main/pd/SKILL.md -o ~/.agents/skills/pd/SKILL.md
```
