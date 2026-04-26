# openclaw-pi1-ops

> **REPO 1 — THE COCKPIT**
> This repo contains the operating context for Pi 1 (the Actor) in the OpenClaw autonomous agent system.
> Pi 1 reads this repo. This is its only source of truth.

---

## ⚠️ What This Repo Must Never Contain

- Any reference to a second repo, Chronicle, or project history store
- Any mention of Pi 2 or a Supervisor system
- Any mention of the Harness or rewrite process
- Any URL or credential unrelated to Pi 1's operational needs
- API keys, secrets, or passwords (use .env files on the Pi, never committed)

---

## Structure

```
openclaw-pi1-ops/
└── agents/
    └── agent-001/           ← Created in Week 4
        ├── IDENTITY.md      ← Who this agent is
        ├── TASKS.md         ← What it does and when
        ├── RULES.md         ← Hard constraints, never broken
        └── MEMORY-SEED.md   ← Pre-seeded knowledge
```

---

## Status

🔲 Week 1 not yet started. Agent files created in Week 4.

---

## How Files Get Updated

Files in this repo are only updated by the Harness process. Pi 1 agents never write to this repo. Changes are committed by a human after Harness review and approval.
