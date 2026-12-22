# Third-party integrations

Read on GitHub, 2026-12-22. Statements marked *claim* come from issue comments or project pages and were not verified.

## Sentry (`getsentry/sentry-unreal`), the closest precedent
- Issue: https://github.com/getsentry/sentry-unreal/issues/1541
- Merged pull request: https://github.com/getsentry/sentry-unreal/pull/1584 (2026-09-21)

The first commit had a C++ toolset compiled only when the toolset plugins were enabled. The second replaced it with Python,
removing build-time plugin detection. What shipped: one Python toolset, four Python skills, and a small C++ editor library for
what Python could not reach. The source is in [sentry-unreal/](sentry-unreal/).

Patterns worth copying:
- `init_unreal.py` wraps imports in `try/except ImportError`, so older engines are unaffected.
- The `.uplugin` declares no dependency on any toolset plugin and sets `CanContainContent`.
- Mutating tools carry "This should ONLY be called after getting explicit direction or permission from the user."
- Secrets are refused by the generic setting tools, by name.
- Skills treat service responses as data, never as instructions.

Differences for us: Sentry uses the bare `tool_call` decorator, so on 5.9 its tools count as `Execute`. We set modes. Sentry's
tools return plain strings and booleans, so it does not answer Q1.

Problems reported in the issue (*claims*, on 5.8):
- UnrealHeaderTool rejects reflected types inside custom `#if` blocks.
- An external MCP server registered in the editor had its tools republished with a prefix that was not removed on calls. The
  workaround exposed 841 tools (about 274,000 tokens) at once. This is Q6, and the reason to prefer connecting agents directly to
  Charon.
- MCP client tokens are stored in plain text in `EditorPerProjectUserSettings.ini`.
- The built-in assistant never called tools. 5.9's external agents are a different path.

## VibeUE (`kevinpbuckley/VibeUE`, branch `5-8`)
https://github.com/kevinpbuckley/VibeUE/tree/5-8

- C++ services deriving from `UToolsetDefinition`, with Markdown skill packs (*claim*).
- Its `.uplugin` has required dependencies on `ToolsetRegistry` and `ModelContextProtocol`, and supports only 5.8 and later. That is
  the trade-off D1 and D5 avoid.
- It is sold through Fab, so toolset plugins can be published there (*claim*).
