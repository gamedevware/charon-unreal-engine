# Charon MCP server: test results

First-hand, 2026-12-22. `dotnet-charon` 2026.4.2 from NuGet, .NET SDK 10.0.116, Ubuntu 24.04. Driven by a small stdio client on
copies of `Content/RpgGameData.gdjs`. Not tested: Windows, macOS, remote data, and use from Unreal.

Complete tool schemas: [charon-mcp-tools-2026.4.2.json](charon-mcp-tools-2026.4.2.json).

## Starting

| Command | Result |
|---|---|
| `dnx dotnet-charon -- VERSION`, package not cached, no terminal | **Fails**, exit code 1: "Tool package download needs confirmation. Run in interactive mode or use the "--yes" command-line option" |
| `dnx dotnet-charon --yes -- VERSION` | Works, about 3 s including download |
| `dnx dotnet-charon --yes -- MCP` | Works, about 2 s to initialize |
| the plugin's `RunCharon.sh MCP` | Works, about 3 s. Nothing but protocol messages on stdout |

The published docs omit `--yes`. An MCP client has no terminal, so a first run fails with their command.
`dnx` is a shell script that runs `dotnet dnx`, so `dotnet` with first argument `dnx` is equivalent.

`RunCharon` is a possible fallback for .NET 8 and 9 users: it exists as `Intermediate/Charon/RunCharon.sh` or `.bat` once the plugin
has run any CLI command. It is copied there again by each editor session, so do not edit it.

## What it offers
Protocol `2025-06-18`. 35 tools, 8 resources, 11 prompts. About 48 KB of tool definitions.

- Read: `data_examine`, `data_find_files`, `data_get_metadata`, `data_get_schema_as_json_schema`, `data_list`, `data_find_by_id`,
  `data_search`, `data_validate`, `data_export`, `data_export_to_file`, `data_get_project_settings`, `data_create_patch`,
  `data_create_patch_to_file`, `data_backup`, `data_backup_to_file`
- Write: `data_create`, `data_update`, `data_delete`, `data_import`, `data_import_from_file`, `data_apply_patch`,
  `data_apply_patch_from_file`, `data_restore`, `data_restore_from_file`
- Localization: `i18n_get_languages`, `i18n_add_language`, `i18n_export`, `i18n_export_to_file`, `i18n_import`, `i18n_import_from_file`
- Code: `generate_uecpp_code`, `generate_csharp_code`, `generate_typescript_code`, `generate_haxe_code`, `generate_lua_code`

**No `schema_*` tools.** The published docs list them, but the schema page is marked `versionadded:: vNext`.

## Behavior
- Every tool takes `dataBase`, a file path or server URL. Relative paths resolve against the server's working directory, which
  differs per client, so agents should pass absolute paths.
- Partial updates work: `data_update` with `{"Id": "Crossbower", "Religious": true}` changed only that field.
- Expected errors are clear and set `isError`. Example: "Document 'Hero' with Id 'Nope' was not found."
- Unexpected errors are generic: an unreachable server gave only "An error occurred invoking 'data_examine'." Suggest improving this
  in Charon.
- `data_validate` on the sample data returned no records.
- A write rewrites the whole file with CRLF line endings, also on Linux, and updates `ToolsVersion`, `RevisionHash` and
  `ChangeNumber`. Because the sample file was written by an older version, built-in schema descriptions and one missing field
  (`EffectTags: null`) were also filled in. The only other change was the requested one.
- `generate_uecpp_code` writes `Public/`, `Private/` and `<Module>.Build.cs` into the output directory. Its defaults differ from the
  asset's saved settings and it skips the plugin's hooks and deferred import, so use the Unreal toolset for Unreal projects.

`data_examine` returns `revisionHash`. Comparing it with the asset's `RevisionHash` property should show whether a reimport is needed;
confirm that both use the same format.
