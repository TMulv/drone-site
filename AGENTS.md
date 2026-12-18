# Agent notes: mulvey.world (drone-site)

## Session memory lives in Notion
Before starting: open "Work log & handoff" (https://app.notion.com/p/3eb8153c8a3e8161a198fa95dfd56d2f), follow "Start here", and read the newest Work Log row for workstream: mulvey.world.
Before stopping: upsert today's Work Log row (Workstream mulvey.world, Website relation Mulvey.World, Log key YYYY-MM-DD|3eb8153c8a3e807ea8cfc528b3b88512). If Notion is unreachable, write HANDOFF-PENDING.md in this repo instead.

## Repo rules
- Static site, no build step. Push to main and GitHub Pages serves mulvey.world. A commit is not a deploy: check the live site before saying it shipped.
- Never re-add a 360 listed in skip.json (validate.js fails if you do).
- Locked 360s stay encrypted. Never write a lock password anywhere.
- No GPS in published files. The map uses town centers only.
- Raw-set stitching runs in the private repo TMulv/drone-inbox.
