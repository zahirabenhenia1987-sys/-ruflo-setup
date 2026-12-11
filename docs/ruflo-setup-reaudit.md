# RuFlo setup re-audit after hardening

**Verdict:** The hardening worked. Both previous HIGH security findings are fixed:
- The `mcp__claude-flow__*` wildcard is now an exact list of 35 read-only tools (`settings.json:16-50`).
- `ruflo-core`, `ruflo-testgen` and `ruflo-intelligence` are disabled (`settings.json:188,191,194`).

There is still one serious gap. A project skill re-grants every claude-flow tool, which gets around the new allowlist. Recommendation #4 (pin the hook `npx` calls) was never applied. The fixes also left the instructions and the still-enabled plugins pointing at agents and tools that no longer load.

The four auditors ran in parallel and say they used only Read, Grep and Glob: no shell, no MCP calls, no edits. I made no changes either. To check which files git tracks, the configuration auditor searched `.git/index` directly. I spot-checked these findings myself and they hold: `settings.json:1-70`, the skill grant (N1) and cost-tracker's `@latest` fallback.

## Previous findings

| Area | Finding | Status | Evidence |
|---|---|---|---|
| Security | `mcp__claude-flow__*` wildcard | **FIXED** | `settings.json:16-50` |
| | `npx` prefix wildcards | **FIXED** (but see N3) | `settings.json:11-15`, pinned to 3.85.6 |
| | Funnel network call / COGNITUM ad | **PARTLY FIXED** | `RUFLO_FUNNEL=0` at `settings.json:7`; `refresh-funnel` still starts via unpinned `npx` (`hook-handler.cjs:1705,304`) |
| | `.env` deny rules | **PARTLY FIXED** | `Read(**/.env)` and `Read(**/.env.*)` at `:53-54`; Bash only blocks the exact `cat .env` (`:55-56`) |
| | Hook timeouts in ms | **FIXED** (but see N4) | Now 5–30 seconds |
| | Spinner auto-enable | **OPEN** | `RUFLO_NO_AUTO_ENABLE` not set |
| Config | Rec #4: pin `hook-handler.cjs:304`; change the `ruflo@latest` hints | **OPEN** | `hook-handler.cjs:304`; `auto-memory-hook.mjs:61,688` |
| | `@alpha` in `.sh` helpers | **OPEN** (low risk: not wired to any hook) | `guidance-hook.sh:8,11` etc. |
| | Runtime files not gitignored; `node_modules`, `*.sqlite`, `*.rvf`, `*.log` | **FIXED** | `.gitignore:22-36`; none of them was ever committed |
| | `/docs/adr` and `/docs/ddd` absolute paths | **FIXED** | `settings.json:293,299` |
| | `memory.persistPath` missing | **OPEN** | `claude-flow.config.json:1-12` |
| | Protector `rules.json` / `allow.json` decision | **PARTLY FIXED** | Ignored as a side effect of `.claude-flow/*-mod/` |
| | Ollama provider, auto features (rec #19) | **OPEN** (needs your decision) | `claude-flow.config.json:5-8` |
| | `.mcp.json` `autoStart` (does nothing) | **OPEN** (harmless) | `.mcp.json:19` |
| Plugins | ruflo-core runs `@latest` | **FIXED** by disabling the plugin, not by pinning | `settings.json:188` |
| | MCP tool set loaded twice | **FIXED** | Only the `.mcp.json` `claude-flow` server is left |
| | Stop hooks duplicated | **PARTLY FIXED** | 3 per Stop → 2 (project hook + cost-tracker) |
| | Rec #12: disable 4 plugins | **PARTLY FIXED** | testgen and intelligence off; cost-tracker and ruvllm still on (`:189-190`) |
| | Plugin agents without `tools:` | **PARTLY FIXED** | 6 enabled agents still have no `tools:` line |
| | Plugin skills using `npx …@latest` | **PARTLY FIXED** | 139 → 74 matches |
| | Rec #11: console updates | **PARTLY FIXED** | Default mode is `ask`; daily check still on; marketplace has no SHA pin (`:196-203`) |
| Instructions | Before/After Any Task `npx` steps | **FIXED** | `CLAUDE.md:141-155` now optional |
| | Swarm-first rules | **PARTLY FIXED** | Threshold now 5+ files (`:128`), but a bug fix still gets 3 agents (`:121`) |
| | Max agents 15 vs 8 | **FIXED** in `CLAUDE.md` | Still 8 in `.claude-flow/CAPABILITIES.md:63,372` |
| | Build/test without `package.json`; phone guard | **FIXED** | `CLAUDE.md:196-197`, `:231` |
| | README files in `.claude/commands` | **FIXED** (moved) | Now `docs/ruflo-commands/**`, but see N6 |
| | Mixed package names and versions | **PARTLY FIXED** | Agents and sparc files use `claude-flow@3.85.6`; `v3.0.0-alpha.1` remains in `planner.md:12` etc. |
| | Non-existent MCP tools, `hooks:` blocks and missing `tools:` in agent files; coordinators told to scale swarms; 500-line rule | **OPEN** | e.g. `hierarchical-coordinator.md:20,618`, `planner.md:18-78`; agent files are unchanged |
| | `github-project-management` skill tools | **OPEN, now worse** | See N1 |

## New problems the fixes introduced or exposed

1. **HIGH: a skill gets around the narrowed allowlist.** `.claude/skills/github-project-management/SKILL.md:5` grants `mcp__claude-flow__*`. While that skill is active, `phone_pair`, `terminal_execute`, `system_reset` and every other claude-flow tool run without asking.
2. **HIGH: the agent types `CLAUDE.md` tells Claude to spawn no longer load.** `coder`, `reviewer` and `researcher` came only from ruflo-core, and `tester` only from ruflo-testgen. This affects the team example (`CLAUDE.md:70-79`), the routing table (`:121-124`) and the Core list (`:185`). The names also disagree: `perf-engineer` vs `performance-engineer`.
3. **MED: enabled plugins still call ruflo-core's tools, which no longer exist.** Skills, agents and commands in swarm, ruvllm, rag-memory, security-audit and cost-tracker use the `mcp__plugin_ruflo-core_ruflo__*` names. Examples: `swarm-init/SKILL.md:5`, `memory-search/SKILL.md:4`, `security-scan/SKILL.md:4`. They will fail, or prompt if they fall back to `mcp__claude-flow__*`. The console's "Ask Claude" buttons also call `ruflo-core:` and `ruflo-intelligence:` commands (`ask-claude.ts:24,33,47`).
4. **MED: cost-tracker's Stop hook may download an unpinned CLI after every turn.** Unless a `ruflo` binary is on PATH, it runs `npx -y @claude-flow/cli@latest` (`track.mjs:111`, `_ruflo-cli.mjs:35`). The statusline fallback is unpinned too (`statusline.cjs:256`).
5. **MED: the 5 s pre-bash timeout probably lets Bash through unchecked.** Claude Code's limit (`settings.json:67`) fires at the same moment as the handler's own 5 s timer (`hook-handler.cjs:1123`). A hook killed by timeout doesn't block the command. How Claude Code handles this is not verified.
6. **MED: `doctor --fix` is auto-approved.** The rule `doctor:*` (`settings.json:15`) also covers `--fix`, which changes files and which `CLAUDE.md:210` recommends.
7. **LOW: tools and commands `CLAUDE.md` names now ask for permission.** For `phone_*`, `swarm_init`, `agent_spawn` and `hive-mind_*` that's good. For `memory_store`, `hooks_post-task` and `npx ruflo@3.85.6 doctor --fix` (`CLAUDE.md:236-237`, different package name) it is mild friction.
8. **LOW:**
   - The moved READMEs have broken relative links (`docs/ruflo-commands/agents/README.md:9-25`).
   - `verification-quality/SKILL.md:24-59` refers to `plugins/ruflo-core/scripts`, which doesn't exist here.
   - `install-manifest.json` hashes may be stale after the edits (not verified).

## Remaining recommended changes, in priority order

1. Remove `mcp__claude-flow__*` from `github-project-management/SKILL.md:5`, or list exact tools there.
2. Change the agent names in `CLAUDE.md` to types that actually load, or re-enable ruflo-core with a pinned CLI. *(needs your decision)*
3. Apply rec #4 now: pin `hook-handler.cjs:304`, `statusline.cjs:256` and the `auto-memory-hook.mjs:61,688` hints to `3.85.6`.
4. Raise the pre-bash timeout to 10.
5. Narrow the doctor rule to the exact command `Bash(npx @claude-flow/cli@3.85.6 doctor)`.
6. Disable cost-tracker, or make sure a pinned `ruflo` binary is on PATH. Decide on ruvllm too. *(needs your decision)*
7. For plugin skills that call ruflo-core's tools: accept the prompts and failures, or re-enable ruflo-core with `RUFLO_MCP_CLI_OVERRIDE` set and drop the `.mcp.json` server. *(needs your decision)*
8. Clean-up: unify the `CLAUDE.md` setup commands on `@claude-flow/cli@3.85.6`; fix `CAPABILITIES.md:63,372`; add `RUFLO_NO_AUTO_ENABLE=1` and `memory.persistPath`; fix the README links; deal with the stale agent files (non-existent tools, `hooks:` blocks, `tools:` lines).

**Not verified:** whether Claude Code honours a skill's `allowed-tools` wildcard for MCP tools, its behaviour when a hook times out, whether a `ruflo` binary is on PATH, the console's stored update mode, and whether the JSON and YAML files parse. The files were only checked by eye; no parser was run.
