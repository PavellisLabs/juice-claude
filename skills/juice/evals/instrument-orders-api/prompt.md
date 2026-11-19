---
tags: [juice]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

our orders-api runs on Juice 10.14 with the rabbitmq outbox. I want it to show up properly in the observability platform (prod and staging, 3 replicas each) and get alerted when outbox deliveries start failing. what do I change in Program.cs and config? the platform repo (Juice.Observability) is checked out next to the Juice repo
