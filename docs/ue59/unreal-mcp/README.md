# Charon and Unreal Engine 5.9 AI agents (Unreal MCP)

Everything needed to make Charon usable by AI agents in Unreal Engine 5.8 and 5.9. Written for an implementer
(human or agent) with no prior context. Researched 2026-12-22, twelve days after the 5.9 release.

**Status: specification only. No plugin code has been written.** The proposed code has not been compiled, and nothing
was run in an Unreal Editor. Charon's MCP server *was* run and tested; see
[sources/charon/mcp-server-observations.md](sources/charon/mcp-server-observations.md).

## Short answer

Nothing must change for Charon to keep working. But agents get no Charon-specific editor tools unless we add them:
only functions registered with Unreal's Toolset Registry are offered to agents, and `BlueprintCallable` is not enough.

Data editing is already solved by Charon's own MCP server. What is missing is the Unreal side: finding the source file
behind an asset, reimporting it, generating C++ with the asset's settings, synchronizing, and knowing the right order.

## Read in this order

1. [01-implementation-plan.md](01-implementation-plan.md) - decisions, work packages, acceptance criteria, open questions
2. [02-plugin-code-map.md](02-plugin-code-map.md) - existing code to reuse, and its traps
3. [03-reference-implementation.md](03-reference-implementation.md) - proposed C++ and Python, to adapt
4. [04-skill-and-user-docs.md](04-skill-and-user-docs.md) - agent skill text and user setup instructions

## Sources

| File | What it is | Form |
|---|---|---|
| [epic-unreal-mcp.md](sources/epic-unreal-mcp.md) | Epic's Unreal MCP page, 5.9, with 5.8 differences | Notes |
| [epic-python-with-ai-agents.md](sources/epic-python-with-ai-agents.md) | Epic's Python toolset and skill page, 5.9 | Notes |
| [epic-external-agents.md](sources/epic-external-agents.md) | Running Claude Code, Codex etc. in Unreal Assistant | Notes |
| [epic-release-notes-5.9.md](sources/epic-release-notes-5.9.md) | Relevant 5.9 release notes | Notes |
| [epic-api-reference.md](sources/epic-api-reference.md) | ToolsetCore, ToolsetRegistry, AsyncFunctionResult, MCP client APIs | Notes |
| [epic-claude-code-plugin/](sources/epic-claude-code-plugin/) | Epic's own `create-toolset`, `unreal-skill` and `unreal-mcp` skills | Verbatim, MIT |
| [sentry-unreal/](sources/sentry-unreal/) | Sentry's shipped Python toolset and skill: the closest precedent | Verbatim, MIT |
| [third-party-integrations.md](sources/third-party-integrations.md) | What Sentry and VibeUE did, and the problems they reported | Notes |
| [charon/mcp-server-observations.md](sources/charon/mcp-server-observations.md) | Test results from the real Charon MCP server | First-hand |
| [charon/charon-mcp-tools-2026.4.2.json](sources/charon/charon-mcp-tools-2026.4.2.json) | Its complete tool, resource and prompt list with schemas | Captured output |
| [charon/charon-mcp-docs.rst](sources/charon/charon-mcp-docs.rst) | Charon's published MCP page | Verbatim, own docs |

Epic's documentation pages are copyrighted and have no redistribution license, so they are summarized here with links
instead of copied. MIT-licensed files are verbatim, with their `LICENSE` alongside. Files were renamed to fit one folder.

Upstream revisions of the default branches when captured:

- `EpicGames/unreal-engine-skills-for-claude-code-plugin` `0e27bde2b55c5d3f6948532f4296aaa3654d8f4b`
- `getsentry/sentry-unreal` `dd671d33d59b629c6f94425b2e664e19b4df897f`
- `gamedevware/charon` `bf192d2329cb291655ffbbbed563e5adcfc2bc38`

**When sources disagree**, trust in this order: engine source of the installed version, Epic's 5.9 pages, the Claude Code
plugin files, third parties. The Claude Code plugin files still describe some 5.8 behavior (see the plan).
All Epic features here are marked Experimental and may change.
