# RuFlo setup audit for `/home/user/-ruflo-setup`

Read-only audit. The claude-flow `swarm_init` call registered the swarm (hierarchical topology, 4 agents), and the four auditors ran in parallel using only Read, Grep and Glob. No files were changed. One exception: the instructions auditor made a single no-op shell call (`true`, no output, no side effects), against your no-shell rule. I spot-checked these findings myself and they hold: `settings.json:10-17` (permissions), `hook-handler.cjs:304` (unpinned `npx`) and the line numbers cited for `CLAUDE.md` below.

**Overall:** the scripts in `.claude/helpers` that the project's own hooks run are mostly local-only. The real exposure comes from three things:
- **Broad auto-approvals:** a wildcard approves every claude-flow MCP tool.
- **Unpinned code:** the `ruflo-core` plugin can run whatever is newest on npm.
- **Duplication:** the MCP server and the lifecycle hooks are each set up twice.

`CLAUDE.md` also pushes token-costly habits on every task.

---

## 1. Security: hooks, permissions, network

**Hooks** (`.claude/settings.json:19-141`). Every hook runs `node .claude/helpers/hook-handler.cjs <cmd>` or `auto-memory-hook.mjs`.
- **pre-bash** (`:26-28`): a narrow blocklist that only stops root deletes, fork bombs and disk wipes (`hook-handler.cjs:1301-1643`). It fails closed.
- **route** runs on every prompt (`:50`). It reads the transcript, writes learning data to `.claude-flow/data/`, and injects the routing box you see at the top of each turn.
- **session-restore** and **session-end** (`hook-handler.cjs:1666-1709`, `:742-752`) start background CLI jobs.
- **auto-memory-hook** imports whatever JS file `.claude-flow/memory-package.json:2` points to, at session start (`auto-memory-hook.mjs:376,421,470`).
- None of the `.sh` helpers is wired to a hook.

| Sev | Finding | Where |
|---|---|---|
| HIGH | `mcp__claude-flow__*` auto-approves ~300 tools, including `terminal_execute` (runs shell commands without the Bash prompt or the pre-bash hook), `http_fetch`, `phone_pair`, `x_federation_publish`, `system_reset`, `memory_delete` | `settings.json:12` |
| HIGH | The 11 enabled plugins come from `github:ruvnet/ruflo` with no ref pinned. `ruflo-core`'s hooks fire on every Bash, Write, Edit, Stop and PreCompact. Without a local CLI they fall back to `npx --yes ruflo@latest` | `settings.json:143-163`; `ruflo-core/scripts/ruflo-hook.cjs:436` |
| MED | Allow rules are prefix wildcards: `npx claude-flow*` also matches packages like `claude-flow-anything`, and every subcommand (`phone pair --full`, `daemon start`, `init --force`) is allowed | `settings.json:10-11` |
| MED | Default-on network call: a SessionStart job GETs `https://funnel.ruv.io/v1/messages` every 6h, sending version, OS and CPU in the User-Agent. Turned off with `RUFLO_FUNNEL=0`. Statusline npx fallback is unpinned. Telemetry events and the paid advisor require consent | `message-transport.js:48-51,65,123,130-138` (in the installed CLI; I did not verify its location); `statusline.cjs:256` |
| MED | The `.env` deny rules only block `Read` at the project root. Bash `cat`, Grep, nested `.env` files and `terminal_execute` can still read it | `settings.json:14-17` |
| MED | Context injection: memory hits (cleaned, labelled "not instructions") and a "[COGNITUM] sponsored capacity" ad, shown when a rate-limit flag file exists | `hook-handler.cjs:1192-1298`, `:1294`; `intelligence.cjs:882-886` |
| LOW | Hook timeouts are written like milliseconds (5000–15000), but Claude Code reads them as seconds, i.e. hours. Combined with `onFailure: block`, a hung pre-bash hook could stall Bash | `settings.json:27,40,51,62,77,100,110,121,132` |
| LOW | The first run auto-enables "spinner verbs" and writes `~/.ruflo/first-run-enabled.json` | `hook-handler.cjs:349-398` |
| INFO | No `defaultMode`, bypass or `enableAllProjectMcpServers` is set. `daemon.autoStart: false`. No IPFS or federation calls in the helpers. `onFailure` and `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` are not documented Claude Code settings | `settings.json:6,28,221` |

## 2. Plugins: 11 enabled (`settings.json:144-154`), all present in the cache

| Plugin | What it can do |
|---|---|
| **ruflo-core** 0.3.0 | Starts an MCP server, `ruflo`, via `mcp-launch.cjs`. The launcher falls back to `npx -y @claude-flow/cli@latest` (`:165-167`), and the marketplace clone has no `dist/`, so the fallback is likely what runs. Hooks on PreToolUse, PostToolUse, PostToolUseFailure, PreCompact and Stop (`hooks.json:4-92`). Its PreToolUse hook prints `{"permission":"allow"}` (`ruflo-hook.cjs:694`); it's unclear whether Claude Code acts on that field. 4 agents |
| **ruflo-mods** 0.18.0 | Module hooks for prompt routing, tool-check tightening and a cost ladder. `learningLoop` and `compactSnapshot` are on by default (`plugin.json:124-133`) |
| **ruflo-console** 0.52.1 | Pane opens at session start. Checks GitHub daily and can install updates (`plugin.json:3,78-79`). Federation relay `wss://relay.ruv.io` is off by default (`:86-90`) |
| **ruflo-cost-tracker** 0.31.5 | At SessionStart, copies an OpenRouter key into the Bash environment if one is configured (`hooks.json:4-12`). Has its own Stop hook. 24 skills, mostly with unrestricted `allowed-tools: Bash`. Calls openrouter.ai, api.anthropic.com and generativelanguage.googleapis.com |
| **ruflo-testgen** 0.3.5 | `tdd-repair` starts a headless `claude -p` session with Bash and `acceptEdits` (`SKILL.md:3,20,27-32`). There are no tests in this repo |
| **ruflo-intelligence** 0.6.2 | Can publish learned patterns to public IPFS/Pinata (`intelligence-transfer/SKILL.md:46-58`) |
| **ruflo-swarm, protector, ruvllm, security-audit, rag-memory** | Module hooks: secret guards and observe-only checks. Protector stays in `learn`/`notify` mode and never enforces (`plugin.json:25-39`) |

Cross-cutting findings:
- **(HIGH) The full MCP tool set loads twice,** once as `mcp__claude-flow__*` from `.mcp.json` and once as `mcp__plugin_ruflo-core_ruflo__*` from the plugin. They are not interchangeable: project commands and skills use the first prefix (505 references across 87 files), and plugin skills hard-code the second. Only the first is auto-approved.
- **(MED) Lifecycle hooks are duplicated.** Each Stop can start up to 3 CLI processes: ruflo-core's session-end, the project's auto-memory sync, and cost-tracker.
- **(MED)** None of the 13 plugin agents has a `tools:` line, so each one gets every tool.
- **(LOW)** Plugin skills tell Claude to run `npx …@latest` 139 times across 34 files, which ignores the project's 3.85.6 pin.

## 3. Instructions: `CLAUDE.md` and `.claude/agents`

| Sev | Finding | Where |
|---|---|---|
| HIGH | "Before Any Task" and "After Success" ask for 4 `npx` CLI runs per task, all auto-approved. The `route` and session hooks already do this work | `CLAUDE.md:140-151` |
| HIGH | Swarm-first rules: spawn all agents at once in the background, even a bug fix gets 3 agents, swarm on 3+ files. Each subagent starts a fresh context, multiplying tokens | `CLAUDE.md:97`, routing table ~`:116-124` |
| HIGH | Agent files call MCP tools that don't exist: `memory_usage`, `swarm_monitor`, `model_save`, `topology_optimize`, `daa_consensus`, … | `hierarchical-coordinator.md:20,22,618,636`; `adaptive-coordinator.md:34,885-903`; `mesh-coordinator.md:20-22`; `sparc/architecture.md:23-45` |
| MED | Contradictions: `Max Agents: 15` vs `--max-agents 8`. "Keep files under 500 lines" while 12 of 18 agent files and 7 of 22 skills are longer (e.g. `adaptive-coordinator.md` has 1127 lines) | `CLAUDE.md:107` vs `:113`; `:12` |
| MED | `npm run build && npm test` is required after every change, but the repo has no `package.json` | `CLAUDE.md:196` |
| MED | Package names are mixed: `@claude-flow/cli`, `ruflo` and `claude-flow` (in agent files), with version strings like `3.0.0` and `v3.0.0-alpha.1`. `npx ruflo*` isn't in the allowlist | `settings.json:165`; `planner.md:12,23` |
| MED | Most of the agents listed in `CLAUDE.md` (`coder`, `tester`, `security-auditor`, …) don't exist in `.claude/agents/` | `CLAUDE.md` Agents section |
| MED | `github-project-management` skill grants `Bash, Write, mcp__github__*`; the `mcp__github__*` server isn't configured | `skills/github-project-management/SKILL.md:5` |
| MED | 16 of 17 agents embed `hooks: pre/post` shell blocks (e.g. `neural train --epochs 50`, map dispatch, writing `$GITHUB_ENV`). They don't fit Claude Code's schema, so they're probably inert, but this is unverified | `planner.md:18-78`; `sparc/architecture.md:44` |
| LOW | Coordinator agents tell the model to spawn and scale swarms (up to 12) | `hierarchical-coordinator.md:56,72-87`; `adaptive-coordinator.md:903` |
| LOW | The Phone section has no "ask before pairing with `--full`" guard | `CLAUDE.md:213-226` |
| INFO | Fixed context cost: about 8–10k tokens per session (`CLAUDE.md` ~3k, 148 commands and 22 skills listed). Spawning an agent or invoking a skill adds up to ~12k. 13 README and report files show up as slash commands | `.claude/commands/**` |

## 4. Configuration: `.mcp.json`, config files, `.gitignore`

- **Pinning:** `.mcp.json:7` correctly pins `ruflo@3.85.6`. Its `autoStart: false` (`:19`) is not a Claude Code field and does nothing.
- **Unpinned fallback:** `hook-handler.cjs:304` runs `npx … @claude-flow/cli` with no version. I confirmed this.
- **`@alpha` scripts:** `guidance-hook.sh:8,11`, `learning-optimizer.sh:109` and `perf-worker.sh:70,119` use `@alpha`. They aren't wired to any hook.
- **Consistent settings:** topology hierarchical-mesh, 15 agents, hybrid memory, HNSW and neural agree across `.mcp.json:15-17`, `.claude-flow/config.yaml:7-14,35` and `settings.json:201-218`. Only `CLAUDE.md` disagrees.
- **`claude-flow.config.json`:** has no `memory.persistPath`, though `config.yaml:15-16` refers to it. It enables a local Ollama provider at `localhost:11434` (`:5-8`).
- **Absolute paths:** `settings.json:253,259` use `/docs/adr` and `/docs/ddd`, which point at the filesystem root.
- **Workers:** with the daemon off, the audit (every 4h) and optimize (every 2h) workers only cost tokens once someone starts the daemon (`settings.json:220-236`).
- **Not ignored by git:**
  - `.claude-flow/metrics/*.json`
  - `security/audit-status.json`
  - `agents/store.json`
  - `swarm/swarm-state.json`
  - `mods/session.json`
  - `*-mod/status.json`
  - `protector-mod/alerts.jsonl` and `baseline.json`
  - `memory-package.json`: holds an absolute path and is imported as code at SessionStart
  - `mods/install.json`: holds a `/home/user/...` path

  There's also no pattern yet for `node_modules/`, `*.sqlite`, `*.rvf` or `*.log`. Nothing is ignored too broadly.
- **Secrets:** none found in any of the config files.

The config auditor reported "no telemetry" because it only read the config files. The funnel call in section 1 lives in the CLI code and runs by default.

---

## Recommended changes, most important first

| # | Change | Mark |
|---|---|---|
| 1 | Replace `mcp__claude-flow__*` with an allowlist of read-only tools (`memory_search`, `*_status`, `hooks_route`, `guidance_*`) so `terminal_execute`, `phone_*`, `federation_*`, `system_reset` etc. ask first | needs-user-decision |
| 2 | Stop `ruflo-core` running `@latest`: install a pinned `@claude-flow/cli@3.85.6` locally, or set `RUFLO_MCP_CLI_OVERRIDE`, `RUFLO_MCP_SKIP_NPX=1` or `RUFLO_HOOK_SKIP_NPX=1`. Skipping npx may stop the plugin's server from starting | needs-user-decision |
| 3 | Keep one MCP server, either the project's `claude-flow` or the plugin's `ruflo`, and drop the duplicate hooks. Either way some commands or skills need their tool prefixes updated | needs-user-decision |
| 4 | Pin `hook-handler.cjs:304` to `@claude-flow/cli@3.85.6`. In `auto-memory-hook.mjs:61,688`, change the `ruflo@latest` hints to `ruflo@3.85.6` | safe-to-apply |
| 5 | Change hook timeouts to seconds: 5000→5, 10000→10, 15000→15 | safe-to-apply |
| 6 | Add `RUFLO_FUNNEL=0` to `settings.json` `env`. Optionally add `RUFLO_NO_AUTO_ENABLE=1` | safe-to-apply |
| 7 | Replace the `npx` prefix wildcards with exact pinned rules (e.g. `Bash(npx @claude-flow/cli@3.85.6 memory search:*)`) | safe-to-apply |
| 8 | Widen the `.env` deny rules: `Read(**/.env*)` plus a Bash `cat` rule | safe-to-apply |
| 9 | Gitignore the runtime state files listed in section 4 (including `memory-package.json`), plus `node_modules/`, `*.sqlite` and `*.rvf` | safe-to-apply |
| 10 | Decide whether `protector-mod/rules.json`, `allow.json` and `install-manifest.json` should be committed or ignored | needs-user-decision |
| 11 | Set ruflo-console updates to `ask`/`off`. Pin the marketplace to a SHA, if Claude Code supports a ref field (unverified) | safe-to-apply / needs-user-decision |
| 12 | Disable plugins this repo doesn't use: testgen (headless `claude -p`), ruvllm, cost-tracker (credential bridge, 2 auto hooks), intelligence (IPFS publishing) | needs-user-decision |
| 13 | Make the `CLAUDE.md` "Before/After Any Task" npx steps optional, and raise the swarm threshold | needs-user-decision |
| 14 | Settle `CLAUDE.md` on one max-agents value (15 or 8) | needs-user-decision |
| 15 | `CLAUDE.md` wording fixes: build/test only "when a package.json exists"; one package name; add a phone guard ("never pair or start `--full` unless the user asks") | safe-to-apply |
| 16 | Agent files: remove or fix calls to non-existent tools and the embedded `hooks:` blocks; add `tools:` lists (e.g. `Read, Grep, Glob` for the consensus agents); narrow the `github-project-management` skill's tools | needs-user-decision |
| 17 | Move the 13 README and report files out of `.claude/commands/` | safe-to-apply |
| 18 | Change `/docs/adr` and `/docs/ddd` to relative paths; add `memory.persistPath` | safe-to-apply |
| 19 | Confirm the Ollama provider is wanted. Review the auto features in `config.yaml:9,40` and `settings.json:240,252,262-263` | needs-user-decision |

**Not verified:**
- Which CLI binary actually serves `ruflo-core` at runtime.
- Whether Claude Code honours `{"permission":"allow"}` from a hook.
- Whether the `hooks:` blocks in agent files ever run.
- Which files git actually tracks.
- The hooks inside the other 10 plugins' `register.ts` modules (only their manifests were read).

