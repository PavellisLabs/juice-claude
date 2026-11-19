---
tags: [juice]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

I just fixed a bug in Juice.EventBus.NATS where a consumer that lost its connection never resumed pulling (commit is on release/10 in the Juice repo checkout, pretend it's the latest one). write the changelog entry for it. don't commit anything
