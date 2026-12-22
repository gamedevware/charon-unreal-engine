# Implementation plan

Paths are relative to `src/GameDevWare.Charon.UnrealEngine/Plugins/Charon/` unless they start with `/`.

## Goal

An agent connected to the editor can complete this without the user clicking anything in Charon's UI:

> "Increase the Crossbower's protection by 1 and make it take effect in the project."

That means: find the asset, find its data file, edit the data (Charon MCP), validate it (Charon MCP), reimport (new).
A schema change additionally needs code generation (new), a C++ build and an editor restart.

## Who does what

| Capability | Provider |
|---|---|
| Read, search, create, update, delete, import, export documents | Charon MCP server, exists |
| Validate data, localization import/export, patches, backups | Charon MCP server, exists |
| Map a `.uasset` to its `.gdjs`/`.gdmp`, connection state and settings | **New Unreal toolset** |
| Reimport an asset from its data file | **New Unreal toolset** |
| Generate C++ with the asset's saved settings, hooks and deferred import | **New Unreal toolset** |
| Synchronize a connected asset with the Charon server | **New Unreal toolset** |
| Correct order of steps, what never to edit | **New agent skill** |
| Edit schemas | Nobody yet: `schema_*` tools are documented but absent from released 2026.4.2 |

## Decisions

**D1. Write the toolset in Python on top of a small C++ editor subsystem.**
One source tree must support UE 5.3 to 5.9. Python files are inert where the registry is missing, so nothing needs
conditional compilation. The C++ subsystem uses only long-standing engine APIs, so it compiles everywhere.
Sentry merged this shape after first trying C++.

Rejected: a C++ toolset.
- 5.8: `UToolsetDefinition` is in the experimental ToolsetRegistry *plugin*, so it would be a hard dependency.
- 5.9: `IToolsetProvider` and `FToolsetRegistration` are in the *engine* module `ToolsetCore`, with no plugin dependency.
  This is the cleanest option once 5.9 is the minimum version; revisit then. It cannot work before 5.9, because
  UnrealHeaderTool does not allow `UCLASS`/`UFUNCTION` inside custom `#if` blocks.

**D2. Do not wrap document CRUD in the toolset.** Charon MCP already has 35 tools. Epic's guidance is not to duplicate.

**D3. Long operations use start and poll, not one blocking call.**
Unreal MCP runs tool calls one at a time on the game thread, and Epic notes Claude Code stops waiting after about
120 seconds. The first Charon CLI run also downloads a NuGet package. Start/poll works the same in 5.8 and 5.9.
`async def` tools are documented in 5.9 only, and how to await a custom C++ operation from them is not documented.

**D4. Ship the skill as a Python `AgentSkill` class.** It works on 5.8 and 5.9. The simpler Markdown form
(`<Plugin>/Skills/<name>/SKILL.md`) is documented for 5.9 only, and needs packaging changes (see T6).

**D5. Do not add ToolsetRegistry, ModelContextProtocol or AllToolsets to `Charon.uplugin`.** Users opt in to
experimental plugins themselves. Without them Charon behaves exactly as today.

**D6. Do not register Charon's MCP server automatically.** 5.9 has `UMCPClientToolsetSubsystem::RegisterMCPServer`, meant
for plugins. Using it would need a compile-time dependency on an experimental 5.9 plugin, and would start a downloaded
executable without asking. Document manual setup first; consider an explicit opt-in button later (WP6).

**D7. Never expose API keys.** Tools may report *whether* a key is stored, never its value. Setting or clearing keys,
connecting and disconnecting stay in the UI.

## Tools to build

Toolset class `CharonTools`, Python package `charon_unreal`.

| Tool | Access | Purpose |
|---|---|---|
| `list_game_data_assets()` | READ | All `UGameDataBase` assets with the info below |
| `get_game_data_asset(asset)` | READ | Source file, class, connection, languages, generation settings |
| `reimport_game_data(asset, save)` | WRITE | Reload from the data file, optionally save the package |
| `start_code_generation(asset)` | EXECUTE | Returns an operation |
| `start_synchronization(asset)` | EXECUTE | Returns an operation. Overwrites the local data file when connected |
| `get_operation(operation_id)` | READ | State, error, whether an editor restart is needed |
| `cancel_operation(operation_id)` | EXECUTE | Stops a running operation |

`start_synchronization` must say in its docstring that it needs explicit user permission.

## Work packages

Do them in order. WP1 and WP2 can ship alone.

### WP0. Baseline on 5.9
1. Build the plugin and the example project against 5.9, then 5.8 and 5.3. Fix breakage separately from this feature.
   Not checked during research. Watch the `EditorStyle` and `HotReload` module dependencies in `CharonEditor.Build.cs`
   and `FAssetTypeActions_Base`; these are old APIs. The 5.9 release notes do not mention removing them.
2. Set `EngineVersion` in `Charon.uplugin` the way existing per-version releases do.

**Accept:** clean builds on all three; existing tests pass; opening, generating and syncing an asset still work.

### WP1. User documentation (no code)
Add the setup section from [04-skill-and-user-docs.md](04-skill-and-user-docs.md) to `/README.md` and release notes.
In the separate `gamedevware/charon` repository, correct `docs/advanced/mcp.rst`: the `dnx` commands need `--yes`, or the
first run fails (tested), and `schema_*` tools should be marked as unreleased until they ship.

**Accept:** on a machine that never ran Charon, following the instructions gives a connected server with its tools.

### WP2. C++ subsystem
1. Move the bodies of `GenerateSourceCode_Execute` and `Sync_Execute` out of `FGameDataEditorToolkit` into a shared helper
   `FGameDataOperations`, keeping UI behavior the same. The toolkit keeps only notifications.
2. Add `UCharonEditorSubsystem` with `BlueprintCallable` functions as in
   [03-reference-implementation.md](03-reference-implementation.md).
3. Stop leaking the API key (T1 below).

**Accept:** compiles on 5.3, 5.8, 5.9. Toolbar buttons behave as before. In the editor's Python console,
`unreal.get_editor_subsystem(unreal.CharonEditorSubsystem).list_game_data_assets()` returns the sample assets.

### WP3. Python toolset
Add `Content/Python/init_unreal.py` and `Content/Python/charon_unreal/`. The plugin has no `Content` folder yet;
`CanContainContent` is already `true`. Add `__pycache__/` to `/.gitignore`.

**Accept:**
- 5.9 with Unreal MCP and All Toolsets: `list_toolsets` shows the toolset, `describe_tools` shows a description for every
  tool and parameter and the right access mode, and each tool works from MCP Inspector.
- 5.9 without those plugins, and 5.3: the editor starts with no new errors or warnings.

### WP4. Agent skill
Add the skill from [04-skill-and-user-docs.md](04-skill-and-user-docs.md).

**Accept:** `AgentSkillToolset.ListSkills` lists it and `GetSkills` returns the full text.

### WP5. Tests and end-to-end check
See "Test plan".

### WP6. Optional, later
- A button in Charon's asset editor that adds the Charon server to `UMCPToolsetSettings`, after confirmation.
- Validation inside Unreal through `FCharonCli::Validate`, if users want agents without Charon MCP.
- A native C++ toolset on `ToolsetCore` when 5.9 becomes the minimum version.
- `AIRuntimeCallable` tools for packaged games: only if there is a real use case.

## Traps

**T1. API key leaks into the editor process.** `FCharonCliCommandRunner::Launch` sets `CHARON_API_KEY` with
`FPlatformMisc::SetEnvironmentVar`, which changes the *editor's* environment and is never undone. Everything the editor
starts later inherits it, which now includes external agents and local MCP servers. Restore the previous value right after
`FMonitoredProcess::Launch()` returns (process creation should be complete by then; confirm in engine source).

**T2. Failures can look like success.** `ICharonTask::AsSequentialRunner` defaults to `ContinueOnFailure`, so the combined
task succeeds even if generation failed. `ICharonTask::FromSimpleDelegate` tasks always succeed. Use `FailOnFirstError` for
agent operations and record the CLI error from `OnCommandFailed(ExitCode, Output)`.

**T3. Sync overwrites local edits.** For a connected asset, sync downloads the server's data over the local file. Code
generation also reads from the *server*, not the local file. So for connected assets, agents must edit the remote data.

**T4. Do not edit data while Charon's editor tab is open on the same asset.** That tab runs its own process on the same
file. Whether it overwrites outside changes was not tested; the skill tells agents to ask the user to close it.

**T5. Generated classes need an editor restart.** Generation registers a deferred import that runs at next startup.
Live Coding cannot add `UFUNCTION`s or change reflected layout reliably.

**T6. `Config/` is git-ignored.** If Markdown skills are used instead of Python, a `Config/FilterPlugin.ini` listing
`/Skills/...` is probably needed for packaged plugins, and `/.gitignore` would hide it. `Content/` is packaged by default
(Sentry ships Python there without a filter entry).

**T7. `init_unreal.py` must fail quietly without the registry.** Import `toolset_registry` first and catch only
`ImportError`. Referencing `unreal.ToolsetDefinition` first would raise `AttributeError` on older engines.

**T8. `mode=` on `tool_call` is documented for 5.9 only.** 5.8 examples use the bare decorator. The reference code
handles both. On 5.9 an undeclared mode counts as `Execute`.

**T9. Meta-tool names differ.** 5.8: `list_toolsets`, `describe_toolset`, `call_tool`. 5.9: `list_toolsets`,
`describe_toolsets`, `describe_tools`, `call_tool`. Do not name them in the skill.

**T10. Large data diffs.** Charon rewrites the whole data file with CRLF line endings, and the first write by a newer
version also updates built-in schema descriptions. Expect big source-control diffs; they are not corruption.

## Test plan

Automated Python tests in `Content/Python/charon_unreal/tests/`, registered with `register_test_runner` (Epic's Python
page). Extend `ToolCallTestCase` and cover every success and error path:
- listing finds a known asset, and an asset's info has an existing absolute source path
- reimport succeeds; reimport with a missing source file raises
- `get_operation` and `cancel_operation` raise on an unknown id
- starting a second operation on the same asset raises
- no tool result contains a stored API key

Tests must create their own temporary assets or restore what they change. The repository's sample assets are
`/Game/RpgGameData` and `/Game/TestData`, backed by `Content/RpgGameData.gdjs` and `Content/TestData.gdjs`.

Manual end-to-end check on 5.9, on a throwaway copy of the example project:
1. Enable Unreal MCP and All Toolsets, connect Claude Code, add the Charon MCP server.
2. Give the prompt from "Goal". Expect the right order, and a changed value in the reimported asset.
3. Add a schema property in Charon's UI, then ask the agent to update the C++ code. Expect generation, a build, and a
   request to restart. After restart the asset is imported again.
4. Disconnect the network and synchronize a connected asset. Expect a clear failure, not success.
5. Repeat step 2 on 5.8.

## Open questions

Answer these from engine source or a running editor before relying on them. Start with Q1; it decides return types.

| | Question | If it fails |
|---|---|---|
| Q1 | Can a Python tool return a C++ `USTRUCT`, such as `unreal.CharonGameDataAssetInfo`? Epic's skill says to use real types; the 5.9 page lists only scalars, `list`, `dict`, `set` and optionals; the 5.8 page mentions dataclasses | Return `dict[str, str]` |
| Q2 | Does `tool_call` accept `mode` on 5.8, and does `unreal.ToolAccessMode` exist there? | The compatibility shim already falls back |
| Q3 | Does `FReimportManager::Reimport` mark the package dirty? | The reference code marks it itself |
| Q4 | Can Unreal's stdio client start `dnx` on Windows, where it is a `.cmd` file? | Use `dotnet` with `dnx` as first argument |
| Q5 | Does an agent in the Unreal Assistant panel also read the project's `.mcp.json`? | Use the MCP Toolset Servers route there |
| Q6 | Do Charon tools called *through* Unreal keep working names? Sentry reported prefix trouble | Connect the agent to Charon directly |
| Q7 | Can `UGameDataBase` assets be passed as `unreal.GameDataBase` parameters by path? | Take an asset path string and load it |
