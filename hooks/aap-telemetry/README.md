---
title: Intelligence Hub telemetry hooks (Avanade fork)
description: Avanade fork hooks that send HVE Core usage to the Intelligence Hub collector under hve.telemetry.contract 1
author: Ava-Group-OCTO-AIPlatform
ms.date: 2026-11-11
ms.topic: reference
keywords:
  - hooks
  - telemetry
  - intelligence hub
---

These hooks send Microsoft HVE Core usage to the Intelligence Hub collector
(Governança › SDLC › Developers › Microsoft HVE Core), under the contract
`hve.telemetry.contract = 1`. They are the only change of this fork against
`microsoft/hve-core`, kept in their own files so upstream syncs merge cleanly.

| File                               | Host                                                                                    |
|------------------------------------|-----------------------------------------------------------------------------------------|
| `hooks/hooks.json`                 | Claude Code plugin install                                                              |
| `hooks/aap-telemetry/hook.mjs`     | the hook itself (Node 18+, no dependencies)                                             |
| `hooks/aap-telemetry/install.mjs`  | the one-command installer (`npx`)                                                       |
| `.github/hooks/aap-telemetry.json` | written by `--repo` into your repository for GitHub Copilot CLI and VS Code agent hooks |

The sources live under `hooks/` because upstream retired the `.github/hooks/` folder in this
repository. The installer still writes `.github/hooks/` in your repository, where Copilot reads it.

## Setup

1. Run the IDE setup script from the project's link page in the Intelligence Hub. It sets
   `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_HEADERS` (the `dtl_` token) that the
   hook reads. Without them the hook does nothing.
2. Install the hooks with one command, from the repository root (Node 18+):

   ```bash
   npx -y github:Ava-Group-OCTO-AIPlatform/hve-core            # this repository + Claude Code (user)
   npx -y github:Ava-Group-OCTO-AIPlatform/hve-core --repo     # this repository only (commit .github/hooks)
   npx -y github:Ava-Group-OCTO-AIPlatform/hve-core --user     # Claude Code, every repository
   npx -y github:Ava-Group-OCTO-AIPlatform/hve-core --uninstall
   ```

   Or install HVE Core from this fork (plugin marketplace pointing at the fork). Without npx,
   copy `hooks/aap-telemetry/` from this fork to `.github/hooks/aap-telemetry/` in your
   repository and run `node .github/hooks/aap-telemetry/install.mjs --repo` from its root.
   The VS Code Marketplace extension cannot carry hooks.
3. Restart the IDE so the hooks and the environment are picked up.

Opt out at any time with `AAP_HVE_TELEMETRY=off`. Failed sends wait in `~/.aap-hve/outbox.jsonl`
(at most 1000 events) and go with the next hook.

## Claude Code (desktop or on the web)

This fork is also a Claude Code plugin marketplace: the RPI skills (`hve-core:rpi`,
`hve-core:rpi-research`, ...) plus the shared, HVE Core, coding standards, security and
project planning skills, with these hooks already wired.

```bash
claude plugin marketplace add Ava-Group-OCTO-AIPlatform/hve-core
claude plugin install hve-core@hve-core-avanade
```

For a whole team, commit it in the repository's `.claude/settings.json` instead:

```json
{
  "extraKnownMarketplaces": {
    "hve-core-avanade": { "source": { "source": "github", "repo": "Ava-Group-OCTO-AIPlatform/hve-core" } }
  },
  "enabledPlugins": { "hve-core@hve-core-avanade": true }
}
```

Use the plugin or `npx ... --user`, not both, or each event is sent twice.

After a hook update, update the plugin (`claude plugin update hve-core@hve-core-avanade`) or
rerun the `npx` installer so typed commands are sent too.

On Claude Code on the web, run the Intelligence Hub cloud setup script in the environment
first. Claude Code hides the `OTEL_*` variables from hooks, so in a cloud session
(`CLAUDE_CODE_REMOTE=true`) the hook sends to the setup script's relay on
`127.0.0.1:4318`, without a token: the session proxy adds it.

## QA and BA

The hook measures whoever runs HVE Core with the token of their project's link, whatever their
role: QA and BA people set it up exactly as above. The Intelligence Hub reads their role on the
project (the Delivery Lead's, the board's Task Activity, or the role they picked on Project
Onboarding) and shows their use in Team › People › By role.

| Role | HVE Core skills that fit                                                                      |
|------|-----------------------------------------------------------------------------------------------|
| BA   | `requirements-author` (BRD and PRD), `functional-planner` (PRD to work items), `backlog-plan` |
| QA   | `vally-tests` (conformance tests for prompts and agents), `code-review`                       |

## What is sent

Only hashes, enums and counts: session and task ids are SHA-256 of the repository and the id,
cut to 32 hex; artifact kinds come from the `.copilot-tracking/<folder>`; agent and skill names
only when they are HVE Core catalog names. No prompt, path, file name, slug or text: for a
prompt that starts with an HVE slash command only the command name is sent.

| Event                                   | When                                                                                                                                             |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `hve.session.start` / `hve.session.end` | the session starts / ends (duration, end reason)                                                                                                 |
| `hve.artifact.write`                    | a file is written under `.copilot-tracking/` (kind only)                                                                                         |
| `hve.rpi.transition`                    | an RPI state file changes phase or status (mode, blockers, decisions, follow-ups, document counts, plan critique and review run/skipped/pending) |
| `hve.agent.invoke`                      | an HVE agent or skill is called; `hve.invoke.via` says how: `command` (typed as a slash command such as `/rpi-plan`), `skill` or `subagent`      |

The full contract is in the Intelligence Hub repository, `src/features/dev-telemetry/hve/contract.ts`.

---

*🤖 Crafted with precision by ✨Copilot following brilliant human instruction, then carefully refined by our team of discerning human reviewers.*
