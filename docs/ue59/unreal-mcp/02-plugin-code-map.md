# Plugin code map

What exists today and matters for this work, as of commit `389b7ff` (plugin 2026.3.4).
`Editor/` below means `src/GameDevWare.Charon.UnrealEngine/Plugins/Charon/Source/CharonEditor/`, and `Runtime/` means the
sibling `Source/Charon/`.

## Data model

| Type | File | Notes |
|---|---|---|
| `UGameDataBase` | `Runtime/Public/GameData/UGameDataBase.h` | Abstract `UPrimaryDataAsset`, base of generated classes. Python name `unreal.GameDataBase`. Has `AssetImportData`, `TryLoad`, `GetRevisionHash`, `GetDocumentIds`, `FindGameDataDocumentById` (virtual C++, not `UFUNCTION`s) |
| `UGameDataImportData` | `Runtime/Public/GameData/UGameDataImportData.h` | Source file plus settings, all `BlueprintReadOnly` and editor-only: `GameDataClassName`, `GameDataDocumentClassName`, `DefineConstants`, `PublishLanguages`, `Optimizations`, `Indentation`, `LineEnding`, `ServerAddress`, `ProjectId`, `ProjectName`, `BranchId`, `BranchName`, `UseApiKeyToSyncOnly` |

- `IsConnected()` is true when `ServerAddress`, `ProjectId` and `BranchId` are all set. Not a `UFUNCTION`.
- `GetNormalizedGameDataPath()` returns the absolute source path, or empty. Not a `UFUNCTION`.
- `Optimizations` is a bit mask: bit N means `ESourceCodeGenerationOptimizations` value N.
- Generated properties are read-only in the editor (`VisibleAnywhere, BlueprintReadOnly`). The data file is the source of
  truth; values in the `.uasset` are replaced on every reimport.

## Editor operations

All in `Editor/Private/GameData/GameDataEditor/FGameDataEditorToolkit.cpp`, reachable only from the asset editor UI.

**`GenerateSourceCode_Execute` (line 386)**
1. Finds the class header with `FSourceCodeNavigation::FindClassHeaderPath`; the module directory is `<header>/../../`,
   and the module name is that directory's name.
2. If connected, loads the API key and uses `FServerApiClient::GetGameDataUrl` (`<server>/view/data/<project>/<branch>/`)
   instead of the local file. A missing key only shows a notification.
3. Falls back to the C++ class name (with prefix) for `GameDataClassName`, and to `UDocument` for the document class.
4. Runs, in sequence: `OnGameDataPreSourceCodeGeneration` tasks, `FCharonCli::GenerateUnrealEngineSourceCode`,
   `DeferredImportGameData`, `OnGameDataPostSourceCodeGeneration` tasks.

**`Sync_Execute` (line 666)**
1. If connected, downloads with `FCharonCli::BackupToFile` to `<data file>.tmp`, then `ReplaceGameDataFile` swaps it in.
   `ReplaceGameDataFile` returns silently if either file is missing.
2. Reimports with `Reimport_Execute`, inherited from `FAssetEditorToolkit`.
3. Wrapped by `OnGameDataPreSynchronization` and `OnGameDataPostSynchronization` tasks.
4. Not connected: only the hooks and the reimport run.

The hooks are public API on `ICharonEditorModule` and users rely on them (T4 templates, for example). Any agent path must
run them too. This is why agents should not call Charon MCP's `generate_uecpp_code` for an Unreal project.

**Deferred import**: `FDeferredGameDataImporter` writes a record under `Intermediate/Charon/Imports/`.
`FCharonEditorModule` processes the records about one second after the next editor start, then deletes them, including
records whose import failed.

**Reimport**: `FGameDataReimportHandler` is registered with `FReimportManager`. Works without UI for `.gdjs` and `.gdmp`.
It returns `Failed` for a missing file, unknown extension or load error, with details only in the log.

**Import of a new asset**: `UImportGameDataFactory` needs `GameDataClass`, or it opens a class picker (interactive) or
fails (automated). Its `ParseFromJson` supports automated settings.

## Command line layer

| Type | File |
|---|---|
| `FCharonCli` | `Editor/Public/GameData/CommandLine/FCharonCli.h`. Static factories for every CLI command |
| `TPreparedCliCommand<T>` | same folder. `Start`, `Stop`, `OnCommandSucceed(T)`, `OnCommandFailed(int32, FString)`; `T` defaults to `int32` |
| `ICharonTask` | `Editor/Public/GameData/ICharonTask.h`. `FromSimpleDelegate`, `AsSequentialRunner` |
| `FCharonCliCommandRunner` | builds and launches the process |
| `FApiKeyStorage` | `Editor/Private/GameData/ServerApi/`. Plain-text key files, one per server and project |

- Start tasks with `Start(ENamedThreads::GameThread)` so events arrive on the game thread.
- Keep a shared pointer to a running task; otherwise it is destroyed and its events never fire.
- `Start` can return `false`, in which case no events fire. Treat that as a failure.
- `AsSequentialRunner` defaults to `ContinueOnFailure`. The other option is `ETaskFailureHandling::FailOnFirstError`.
- `FromSimpleDelegate` runs on `AnyThread` by default. Pass `ENamedThreads::GameThread` for anything touching `UObject`s.
- In `TPreparedCliCommand`, the generic `OnFailed` is raised from inside `OnCommandFailed`. Do not depend on which of your
  own handlers runs first.
- Commands run `Intermediate/Charon/RunCharon.sh` or `.bat`, copied from `Resources/Scripts/`. The script installs or
  updates the `dotnet-charon` tool on *every* run, so a run can be slow or need the network. It needs .NET 8 or later.

## Existing tests

Runtime tests are in `src/GameDevWare.Charon.UnrealEngine/Source/CharonPluginGame/Tests/`, using
`TEST_CASE_NAMED` inside `#if WITH_TESTS`. There are no tests for `CharonEditor`.
Usage examples of `FCharonCli`, including validation, are in
`Source/CharonPluginGameEditor/Private/CharonCliExamples/`.
