# juice-claude

A [Claude Code](https://claude.com/claude-code) plugin for working on [Juice](https://github.com/creatorflow-io/Juice):
the framework, the `Juice.*` services, the [Juice Observability](https://github.com/creatorflow-io/Juice.Observability)
platform and [juice-docs](https://github.com/creatorflow-io/juice-docs).

It adds one skill, `juice`, which Claude loads on its own when a task involves Juice code, a Juice service, the
platform, or a Juice release. It covers:

- the rules that hold across the codebase (Juice.MediatR, `IOperationResult`, `TransactionBehavior` and the outbox,
  `MessageContext`, migrations for PostgreSQL and SQL Server, multi-tenancy);
- the framework's architecture notes: messaging and the outbox, domain patterns, DI, extensions;
- the service layout and a checklist for a new service;
- instrumenting a service for the platform, signal packs, and Juice Agent custom actions and updates;
- versions, changelogs, branches, PRs and rebuilding juice-docs.

## Install

In Claude Code:

```
/plugin marketplace add creatorflow-io/juice-claude
/plugin install juice@juice-claude
```

Update later with `/plugin marketplace update juice-claude`.

## Layout

| Path | Contents |
|---|---|
| `skills/juice/SKILL.md` | the rules, the repo map, and which reference to read for which task |
| `skills/juice/references/` | `framework.md` (and `framework/` notes), `services.md`, `observability.md`, `release-and-docs.md` |
| `skills/juice/evals/` | test cases for the skill, in the layout `claude plugin eval` reads |

## Changing it

Keep `SKILL.md` short and put detail in a reference that `SKILL.md` points to. When the framework changes in a way the
notes describe (a renamed API, a new rule), update the note in the same batch of work. Raise `version` in
`.claude-plugin/plugin.json` so installs pick up the change.
