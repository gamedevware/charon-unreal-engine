# Epic: API reference notes (5.9)

From the 5.9 API reference, read 2026-12-22. Base URL: `https://dev.epicgames.com/documentation/unreal-engine/API/`.
Signatures only; engine source is authoritative.

## ToolsetCore: engine runtime module, new option in 5.9
`Runtime/ToolsetCore`, in `Engine/Source/Runtime/ToolsetCore/`. No plugin dependency.

- `IToolsetProvider` (`ToolsetCore/ToolsetProvider.h`): contract for classes exposing tools. Overrides include
  `UsesInstanceDispatch`, `ResolveToolDispatchTarget`, `UsesInstanceArgument`, `GetToolsetVersion`, `GetToolsToHide`,
  `IsToolsetHidden`. Called on the class default object. Many engine subsystems implement it, for example
  `UEditorActorSubsystem`.
- `FToolsetRegistration(UClass*)` (`ToolsetCore/ToolsetRegistration.h`): hold as a member. Registers when a registry exists,
  before or after construction, and unregisters on destruction. `IsRegistered()`. Game thread only. Must not outlive engine
  shutdown.
- `IToolsetRegistrar` (`ToolsetCore/ToolsetRegistrar.h`): the live registry as a modular feature. `RegisterToolsetClass` returns
  whether the class is registered.

Future C++ version for a 5.9 minimum: `UCharonEditorSubsystem` implements `IToolsetProvider`, returns true from
`UsesInstanceDispatch`, returns itself from `ResolveToolDispatchTarget`, tags functions `AICallable`, and the module holds an
`FToolsetRegistration`. No Python and no experimental plugin dependency.

## ToolsetRegistry: experimental plugin
`Plugins/ToolsetRegistry`, in `Engine/Plugins/Experimental/ToolsetRegistry/`.

- `UToolsetDefinition` (`ToolsetRegistry/ToolsetDefinition.h`): abstract base, `UObject` plus `IToolsetProvider`. Tools without an
  access mode count as `Execute`.
- `UToolsetRegistry` (`ToolsetRegistry/UToolsetRegistry.h`), static and Blueprint-callable, so also usable from Python:
  `RegisterToolsetClass`, `UnregisterToolsetClass`, `IsAvailable`, `IsToolsetRegistered`, `IsToolsetClassRegistered`,
  `GetToolsetJsonSchema(Class)`, `GetAllToolsetJsonSchemas`, `ExecuteTool(Toolset, Tool, JsonInput, ParentCall)`. The schema and
  execute functions are useful for testing.
- `UAgentSkill` (`ToolsetRegistry/AgentSkill.h`): `Description`, `GetDetails()`.
- `FMarkdownSkill` (`ToolsetRegistry/MarkdownAgentSkills.h`): one `SKILL.md` folder.
- `EToolAccessMode`; wire values `read`, `write`, `execute`.

## AsyncFunctionResult: engine runtime module
`Runtime/AsyncFunctionResult`. `UAsyncFunctionResult` is the promise-like base (`bIsComplete`, `Error`, `OnCompleted`, `SetError`).
Ready-made: `Void`, `Bool`, `Int`, `Float`, `String`, `StringArray`, `Json`, `Object`, each with `SetValue`.

Epic's `create-toolset` skill still names `UToolCallAsyncResult` as the base. In the 5.9 reference the remaining
`UToolCallAsyncResult*` classes derive from `UAsyncFunctionResult`, and the pages for `UToolCallAsyncResult` and
`UToolCallAsyncResultString` were empty. So C++ async tools differ between 5.8 and 5.9: another reason for start/poll (D3).

## MCP Client Toolset: experimental plugin
`Plugins/MCPClientToolsetEditor`, in `Engine/Plugins/Experimental/Toolsets/MCPClientToolset/`.

- `UMCPToolsetSettings` (`MCPClientToolset/MCPToolsetSettings.h`): `Config=EditorPerProjectUserSettings`, so settings are per user and
  not shared through source control. Array `MCPServers`. Changes apply without a restart.
- `FMCPServerConfig`: `bEnabled`, `Name` (unique, used as the toolset name), `Description`, `Transport`, `RetryBackoffBaseSeconds`,
  server URL and OAuth fields. `HasEndpoint()` says stdio uses `ExePath`. The reference omits the types of `ExePath` and `Args`, and
  lists no field for environment variables; read the header.
- `EMCPTransport`: Legacy SSE, Streamable HTTP, Stdio.
- `UMCPClientToolsetSubsystem` (`MCPClientToolset/MCPClientToolsetSubsystem.h`): `RegisterMCPServer(Config)`,
  `UnregisterMCPServer(Name)`, `ForceReconnect`, `RefreshFromSettings`. Plain C++, not `UFUNCTION`s. The first is documented as the way
  for plugins to add servers; a duplicate name logs an error and does nothing.
