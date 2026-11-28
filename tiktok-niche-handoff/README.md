# Handoff package: TikTok Niche Profile Analyzer

This folder holds everything from the research phase, laid out to drop straight into your project repo.

## How to use it

1. Copy everything in this folder into the **root** of your local project repo:
   ```
   your-repo/
     CLAUDE.md                ← project rules Claude Code loads automatically
     docs/
       HANDOFF.md             ← start here: status, facts, decisions, task list
       research/report.md     ← full synthesized research report
       research/notes/*.md    ← the six detailed, cited research notes
       findings/              ← empty; results of experiments go here
   ```
   If your repo already has a `CLAUDE.md`, append this one's contents to it instead of overwriting.
   You can delete this `README.md` after copying.
2. Request your TikTok data export now: **JSON** format, **All data**. It can take days to be ready and expires about 4 days after that.
3. Open Claude Code in the repo and paste the kickoff prompt below.

## Kickoff prompt

```
We're picking up a project from a research handoff. Read CLAUDE.md, then docs/HANDOFF.md
in full, then skim docs/research/report.md. Don't re-do the research. Build on it, and
verify only the items HANDOFF.md marks as unverified when a task depends on them.

Then:
1. Look at what's already in this repo and tell me how you'd adapt the recommended stack
   in HANDOFF.md section 5 to it (or confirm the defaults if the repo is empty).
2. Start Phase 0: do T1 (scaffold, including .gitignore for data/private/ and exports)
   and T2 (synthetic fixtures for export layouts A-D plus localized and TXT variants,
   and a tolerant parser that normalizes them into the events schema), with tests.
3. When T1-T2 pass, tell me what you need from me (e.g. my real export in data/private/)
   to run T3 (zero-network stats) and T4 (the oEmbed probe).
```
