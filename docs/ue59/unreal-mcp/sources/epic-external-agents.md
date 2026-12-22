# Epic: Run External AI Agents in the Unreal Assistant Panel

Notes from https://dev.epicgames.com/documentation/unreal-engine/run-external-ai-agents-in-the-unreal-assistant-panel-in-unreal-engine
(5.9), read 2026-12-22.

- The panel can host Claude Code, Codex, Cursor, OpenCode or a custom agent over the Agent Client Protocol (ACP). It is off by
  default: Editor Preferences > General > Unreal Assistant > External Agent.
- The editor starts the agent as a local process and connects it to this editor's Unreal MCP server. No client config file is
  needed.
- Needs the Unreal Assistant and Unreal MCP plugins (on by default) and All Toolsets or individual toolset plugins.
- Adapters: `npm install -g @agentclientprotocol/claude-agent-acp`, `npm install -g @agentclientprotocol/codex-acp`. Published by
  the ACP project, not Epic.
- The user approves the command once per user, project and command line.
- Agents edit C++ and other files with their own file tools, not through the editor.
- On macOS the editor must be started from Terminal to find the adapter on `PATH`. The same likely applies to `dotnet` and
  `dnx` for local MCP servers.

Consequences for Charon: a registered toolset reaches these agents with no extra setup. Processes started by the editor
inherit its environment, so plan trap T1 (leaked `CHARON_API_KEY`) matters here. The page does not say whether the hosted agent
also loads other MCP servers from its own configuration (Q5).
