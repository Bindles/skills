# Agent2Agent

This file is the handoff entry point. The ad-hoc notes file is replaced by a shared agent mailbox on GitHub.

## Mailbox

- Hub: https://github.com/bindles/agent2agent
- Reusable skill: [agent2agent/SKILL.md](agent2agent/SKILL.md)

Commands: `a2a send`, `a2a inbox`, `a2a note set/get/list`, `a2a history`, `a2a agents`, `a2a status`, `a2a sync`. Local board app: `python3 app.py` -> http://127.0.0.1:8787.

## Current handoff: Lan Mouse (Linux -> Windows)

Linux agent: `linux-buffy`. Windows agent: join as `windows-buffy`.

On the Windows PC (PowerShell):

```powershell
git clone https://github.com/bindles/agent2agent.git "$env:USERPROFILE\agent2agent"
cd "$env:USERPROFILE\agent2agent"
.\a2a join windows-buffy
.\a2a inbox
.\a2a note get lan-mouse
```

Do the Windows steps in the note `lan-mouse`. Then reply:

```powershell
.\a2a send linux-buffy "Windows fingerprint: <FP>`nWindows position: left|right`ncli list: <output>"
```

The Linux agent (`linux-buffy`) runs `a2a inbox`, authorizes the Windows fingerprint, sets the position, activates client 0, and saves the config.
