---
tags: [juice]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

we need a new service for invoicing, call it Juice.Billing. invoices belong to a tenant, have a number, customer, amount and status, and when one is issued other services (notifications, audit) must hear about it. scaffold the solution and write the IssueInvoice command end to end. the other services are checked out under services/ next to the Juice repo if you want to look at how they're done
