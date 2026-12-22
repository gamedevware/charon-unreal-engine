# Epic: Unreal MCP in Unreal Editor

Notes from Epic's page, read 2026-12-22. Not a copy; follow the links for full text.
- 5.9: https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?lang=en-US
- 5.8: https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor?application_version=5.8

## What it is
An MCP server inside the editor process. Status: Experimental. Plugin identifier `ModelContextProtocol`, displayed as Unreal
MCP. Supports tools and resources, not prompts. Tools come from the Toolset Registry, which other AI features in the engine
also use, so a toolset is written once.

## Setup
- Enable **Unreal MCP** (on by default in 5.9) and **All Toolsets** (off by default). Both enable Toolset Registry. Toolset
  plugins can also be enabled one by one.
- Endpoint `http://127.0.0.1:8000/mcp`. Auto-start is on by default.
- Settings: Editor Preferences > Agentic Workflows > Model Context Protocol. **Generate Client Config** writes the client's
  file: project root for installed engines, engine root for source builds. JSON configs are merged; an existing Codex TOML is
  not changed.
- Project-wide instructions for all agents: Project Settings > Agentic Workflows > Model Context Protocol > Instructions,
  stored in `DefaultGame.ini`.
- Commandlets need `-ModelContextProtocolStartServer`. `-ModelContextProtocolPort=N` overrides the port.

## Console commands
`ModelContextProtocol.StartServer [port]`, `.StopServer`, `.RefreshTools`, `.GenerateClientConfig <Client|All>` with
`ClaudeCode`, `Cursor`, `VSCode`, `Gemini`, `Codex`.

## Tool search
On by default. `tools/list` returns only `list_toolsets`, `describe_toolsets` (option `include_schemas`), `describe_tools` and
`call_tool`. An agent often sees only a toolset's name and description, so that text must stand alone.

## Toolsets
- A toolset is any class implementing `IToolsetProvider`. Usual base: `unreal.ToolsetDefinition` or `UToolsetDefinition`.
  Existing editor subsystems and function libraries can implement the interface directly.
- C++ toolsets register at module startup, Python ones from the plugin's `init_unreal.py`.
- Names: C++ `<Plugin>.<Class>` without `U`; Python uses the module path, for example
  `geometry_toolset.geometry_ops.GeometryTools`. Ours would be `charon_unreal.toolsets.charon.CharonTools`.
- Use C++ when Python lacks the API, the signature needs reflected types Python hints cannot express, calls are very
  frequent, or the tool must run in cooked builds.
- C++: `UCLASS(BlueprintType, Hidden)`, `UFUNCTION(meta = (AICallable, AIAccessMode = "Read"))`, registered with
  `UToolsetRegistry::RegisterToolsetClass()`. Doc comments become descriptions. Epic's example is `UAttributeSetToolset` in
  `Engine/Plugins/Experimental/Toolsets/GASToolsets/Source/GASToolsets/Private/AttributeSetToolset.h`.

| Metadata | Meaning |
|---|---|
| `AICallable` | The function is a tool |
| `AIRuntimeCallable` | Also allowed in cooked builds; the only thing limiting what a packaged game exposes |
| `AIAccessMode` | `Read`, `Write` or `Execute`. Default `Execute`. Epic says to set it on every tool. Clients use it to decide on confirmation |
| `AIIgnore` | Not a tool, and no validation error |

Tools are static unless the class overrides `UsesInstanceDispatch()` or `UsesInstanceArgument()` (reserves the parameter name
`instance`).

For schemas known only at runtime: implement `IModelContextProtocolTool` and call
`IModelContextProtocolModule::GetChecked().AddTool(Tool)`.

## Agent skills
- Python: class with `@agent_skill` deriving from `unreal.AgentSkill`. C++: derive from `UAgentSkill`.
- Markdown (5.9 page only): a folder with `SKILL.md` and `name`/`description` frontmatter, found in `<Plugin>/Skills/` of every
  enabled plugin, `<Project>/Skills/` and `Engine/Extras/AgentTools/Skills/`. Key: `/Skills/<PluginName>/<folder>`.
- Agents load them with `AgentSkillToolset.GetSkills`.

## Behavior to design for
- Tool calls run one at a time on the game thread. Clients should not overlap calls. (Epic's Claude Code plugin says
  concurrent requests are accepted; the server serializes dispatch either way.)
- Claude Code stops waiting after about 120 seconds. Progress heartbeats need a client `progressToken`. Epic advises splitting
  long work into shorter calls.
- After changes run `RefreshTools` and reconnect. New `UFUNCTION`s need an editor restart.

## Security
Loopback only, no authentication. Any local process can call the tools. An `Origin` allow-list guards against web pages.

## Debugging
Log categories `LogModelContextProtocol` and `LogToolsetRegistry`. MCP Inspector: run
`npx @modelcontextprotocol/inspector`, then connect to the endpoint with Streamable HTTP.

## Differences in 5.8

| | 5.8 | 5.9 |
|---|---|---|
| Auto-start | off | on |
| Preferences location | General | Agentic Workflows |
| Meta-tools | `list_toolsets`, `describe_toolset`, `call_tool` | four, see above |
| Python registration text | "registry discovers them at startup" | explicit `Registration` in `init_unreal.py` |
| Python decorator | `@toolset_registry.tool_call` | `@toolset_registry.tool_call(mode=...)` |
| Access modes, Markdown skills | not on the page | documented |

Sentry registers explicitly and supports 5.8, so explicit registration works on both.
