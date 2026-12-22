# Reference implementation

**Not compiled and not run.** Use it as a precise starting point: verify each engine call against the source of the
versions you build. Traps T1 to T10 are in [01-implementation-plan.md](01-implementation-plan.md).

Paths are relative to `src/GameDevWare.Charon.UnrealEngine/Plugins/Charon/`.

```
Content/Python/init_unreal.py
Content/Python/charon_unreal/__init__.py
Content/Python/charon_unreal/toolsets/__init__.py
Content/Python/charon_unreal/toolsets/charon.py
Content/Python/charon_unreal/skills/__init__.py
Content/Python/charon_unreal/skills/game_data.py
Content/Python/charon_unreal/tests/...
Source/CharonEditor/Public/GameData/UCharonEditorSubsystem.h
Source/CharonEditor/Private/GameData/UCharonEditorSubsystem.cpp
Source/CharonEditor/Private/GameData/FGameDataOperations.h
Source/CharonEditor/Private/GameData/FGameDataOperations.cpp
```

## 1. Shared operations helper

Extract the logic from the toolkit so that the UI and agents run the same code.

```cpp
// FGameDataOperations.h
#pragma once

#include "GameData/ETaskFailureHandling.h"
#include "GameData/ICharonTask.h"
#include "GameData/UGameDataBase.h"
#include "GameData/CommandLine/TPreparedCliCommand.h"

struct FGameDataOperation
{
	/** CLI command doing the main work. Null when synchronizing an asset that is not connected. */
	TSharedPtr<TPreparedCliCommand<>> MainCommand;
	/** Whole sequence, including user hooks. Not started. */
	TSharedPtr<ICharonTask> Sequence;
	/** Errors from steps that cannot fail as tasks, such as file replacement and reimport. */
	TSharedRef<FString> StepError = MakeShared<FString>();
};

class FGameDataOperations
{
public:
	/** Both return false and set OutError when the operation cannot be prepared, for example without an API key. */
	static bool PrepareSourceCodeGeneration(UGameDataBase* GameData, ETaskFailureHandling FailureHandling,
		FGameDataOperation& OutOperation, FText& OutError);
	static bool PrepareSynchronization(UGameDataBase* GameData, ETaskFailureHandling FailureHandling,
		FGameDataOperation& OutOperation, FText& OutError);

	/** Reimports synchronously. Returns an empty string on success. */
	static FString Reimport(UGameDataBase* GameData);

	/** Module directory of the generated code, or empty when the class header cannot be found. */
	static FString GetSourceCodeDirectory(const UGameDataBase* GameData);
};
```

Extraction rules:
- Move the code, do not rewrite it. Copy from `GenerateSourceCode_Execute` and `Sync_Execute` step by step.
- Replace `BroadcastMissingApiKey` with `OutError`. The toolkit shows its notification when the call returns `false`.
- The toolkit passes `ContinueOnFailure` to keep today's UI behavior. The subsystem passes `FailOnFirstError`.
- Replace `CreateSP(this, ...)` delegates with lambdas that hold a `TWeakObjectPtr<UGameDataBase>`.
- Run file replacement and reimport on `ENamedThreads::GameThread`, and write problems to `StepError`. If the download is
  missing, `ReplaceGameDataFile` must now report it instead of returning silently.

```cpp
FString FGameDataOperations::Reimport(UGameDataBase* GameData)
{
	if (!GameData || !GameData->AssetImportData)
	{
		return TEXT("The asset has no import data.");
	}
	const FString SourceFile = GameData->AssetImportData->GetNormalizedGameDataPath();
	if (SourceFile.IsEmpty() || !FPaths::FileExists(SourceFile))
	{
		return FString::Printf(TEXT("Source file '%s' does not exist."), *SourceFile);
	}
	// Second and third arguments: do not ask for a missing file, do not show a notification.
	if (!FReimportManager::Instance()->Reimport(GameData, false, false))
	{
		return FString::Printf(TEXT("Failed to reimport '%s'. See the Output Log for details."), *SourceFile);
	}
	GameData->MarkPackageDirty();
	return FString();
}
```

## 2. Editor subsystem

No reference to any toolset type, so it compiles on every supported engine version.

```cpp
// UCharonEditorSubsystem.h
#pragma once

#include "CoreMinimal.h"
#include "EditorSubsystem.h"
#include "GameData/UGameDataBase.h"
#include "UCharonEditorSubsystem.generated.h"

struct FGameDataOperation;
class ICharonTask;

UENUM(BlueprintType)
enum class ECharonOperationState : uint8 { Running, Succeeded, Failed, Canceled };

/** Where a game data asset comes from and how its C++ code is generated. */
USTRUCT(BlueprintType)
struct CHARONEDITOR_API FCharonGameDataAssetInfo
{
	GENERATED_BODY()

	/** Object path of the asset. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString AssetPath;
	/** Name of the generated C++ class of the asset. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString ClassName;
	/** Absolute path of the data file the asset is imported from. Empty if unknown. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString SourceFile;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") bool bSourceFileExists = false;
	/** Module directory that receives the generated code. Empty if the class source is not found. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString SourceCodeDirectory;
	/** Revision of the data loaded in the asset. Differs from the file's revision when a reimport is needed. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString RevisionHash;
	/** Languages kept in the asset. Empty means all. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") TArray<FString> PublishLanguages;
	/** True when the data lives on a Charon server and the source file is only a local copy. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") bool bConnected = false;
	/** Address of the data on the server. Empty when not connected. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString RemoteDataUrl;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString ProjectName;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString BranchName;
	/** Whether an API key for the server is stored on this machine. The key itself is never exposed. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") bool bHasApiKey = false;
};

/** State of a long-running Charon operation. */
USTRUCT(BlueprintType)
struct CHARONEDITOR_API FCharonOperationStatus
{
	GENERATED_BODY()

	/** Empty when the operation could not be started; Error then has the reason. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString OperationId;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString AssetPath;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") ECharonOperationState State = ECharonOperationState::Failed;
	UPROPERTY(BlueprintReadOnly, Category = "Charon") FString Error;
	/** The project must be built and the editor restarted before the result can be used. */
	UPROPERTY(BlueprintReadOnly, Category = "Charon") bool bRestartRequired = false;
};

UCLASS()
class CHARONEDITOR_API UCharonEditorSubsystem : public UEditorSubsystem
{
	GENERATED_BODY()
public:
	virtual void Deinitialize() override;

	UFUNCTION(BlueprintCallable, Category = "Charon")
	TArray<FCharonGameDataAssetInfo> ListGameDataAssets() const;

	UFUNCTION(BlueprintCallable, Category = "Charon")
	FCharonGameDataAssetInfo GetGameDataAssetInfo(const UGameDataBase* GameData) const;

	/** Returns an empty string on success, otherwise the error. */
	UFUNCTION(BlueprintCallable, Category = "Charon")
	FString ReimportGameData(UGameDataBase* GameData, bool bSave);

	UFUNCTION(BlueprintCallable, Category = "Charon")
	FCharonOperationStatus StartSourceCodeGeneration(UGameDataBase* GameData);

	UFUNCTION(BlueprintCallable, Category = "Charon")
	FCharonOperationStatus StartSynchronization(UGameDataBase* GameData);

	/** OperationId of the result is empty when the operation is unknown. */
	UFUNCTION(BlueprintCallable, Category = "Charon")
	FCharonOperationStatus GetOperation(const FString& OperationId) const;

	UFUNCTION(BlueprintCallable, Category = "Charon")
	FCharonOperationStatus CancelOperation(const FString& OperationId);

private:
	struct FEntry
	{
		FCharonOperationStatus Status;
		TSharedPtr<FGameDataOperation> Operation; // keeps the running task alive
	};
	TMap<FString, FEntry> Operations;

	/** Error for conditions that forbid changes now: null asset, Play In Editor, operation running on the asset. */
	FString GetBlockingError(const UGameDataBase* GameData) const;
	FCharonOperationStatus Start(UGameDataBase* GameData, TSharedRef<FGameDataOperation> Operation, bool bRestartRequired);
	void Finish(const FString& OperationId, bool bSucceeded);
};
```

The error string from `ReimportGameData` is deliberate: Unreal's Python binding turns a `bool` result with output
parameters into `None` on `false`, which would lose the message. The Python tool raises an exception from it.

Main parts of the implementation:

```cpp
TArray<FCharonGameDataAssetInfo> UCharonEditorSubsystem::ListGameDataAssets() const
{
	FARFilter Filter;
	Filter.ClassPaths.Add(UGameDataBase::StaticClass()->GetClassPathName());
	Filter.bRecursiveClasses = true;
	TArray<FAssetData> Assets;
	IAssetRegistry::GetChecked().GetAssets(Filter, Assets);

	TArray<FCharonGameDataAssetInfo> Result;
	for (const FAssetData& Asset : Assets)
	{
		// Loads the asset: import settings are not in asset registry tags.
		if (const UGameDataBase* GameData = Cast<UGameDataBase>(Asset.GetAsset()))
		{
			Result.Add(GetGameDataAssetInfo(GameData));
		}
	}
	return Result;
}

FString UCharonEditorSubsystem::GetBlockingError(const UGameDataBase* GameData) const
{
	if (!GameData || !GameData->AssetImportData) { return TEXT("Not a game data asset with import settings."); }
	if (GEditor && GEditor->PlayWorld) { return TEXT("Stop Play In Editor first."); }
	for (const auto& Pair : Operations)
	{
		if (Pair.Value.Status.State == ECharonOperationState::Running &&
			Pair.Value.Status.AssetPath == GameData->GetPathName())
		{
			return FString::Printf(TEXT("Operation '%s' is still running on this asset."), *Pair.Key);
		}
	}
	return FString();
}

FCharonOperationStatus UCharonEditorSubsystem::Start(
	UGameDataBase* GameData, TSharedRef<FGameDataOperation> Operation, bool bRestartRequired)
{
	const FString Id = FGuid::NewGuid().ToString(EGuidFormats::Digits);
	FEntry& Entry = Operations.Add(Id);
	Entry.Status.OperationId = Id;
	Entry.Status.AssetPath = GameData->GetPathName();
	Entry.Status.State = ECharonOperationState::Running;
	Entry.Status.bRestartRequired = bRestartRequired;
	Entry.Operation = Operation;

	const TWeakObjectPtr<UCharonEditorSubsystem> WeakThis(this);
	if (Operation->MainCommand.IsValid())
	{
		Operation->MainCommand->OnCommandFailed().AddLambda([WeakThis, Id](int32 ExitCode, FString Output)
		{
			UCharonEditorSubsystem* This = WeakThis.Get();
			FEntry* Found = This ? This->Operations.Find(Id) : nullptr;
			// Set even if already finished: handler order is not guaranteed.
			if (Found && Found->Status.State != ECharonOperationState::Canceled)
			{
				Found->Status.Error = FString::Printf(TEXT("Charon exited with code %d. %s"), ExitCode, *Output);
			}
		});
	}
	Operation->Sequence->OnSucceed().AddLambda([WeakThis, Id] { if (WeakThis.IsValid()) { WeakThis->Finish(Id, true); } });
	Operation->Sequence->OnFailed().AddLambda([WeakThis, Id] { if (WeakThis.IsValid()) { WeakThis->Finish(Id, false); } });

	if (!Operation->Sequence->Start(ENamedThreads::GameThread)) { Finish(Id, false); }
	return Operations[Id].Status;
}

void UCharonEditorSubsystem::Finish(const FString& OperationId, bool bSucceeded)
{
	FEntry* Entry = Operations.Find(OperationId);
	if (!Entry || Entry->Status.State != ECharonOperationState::Running) { return; } // canceled or already finished

	if (Entry->Operation.IsValid() && !Entry->Operation->StepError->IsEmpty())
	{
		bSucceeded = false;
		Entry->Status.Error = *Entry->Operation->StepError;
	}
	if (!bSucceeded && Entry->Status.Error.IsEmpty())
	{
		Entry->Status.Error = TEXT("The operation failed. See the Output Log for details.");
	}
	Entry->Status.State = bSucceeded ? ECharonOperationState::Succeeded : ECharonOperationState::Failed;
	Entry->Status.bRestartRequired &= bSucceeded;
}
```

Notes:
- Do not release `Entry.Operation` inside `Finish`; it runs from that task's own delegate. Release finished entries when the
  next operation starts, and keep about 32 statuses for late polling.
- `CancelOperation`: set `Canceled` first, then call `Sequence->Stop()`, so that the failure event is ignored.
- `Deinitialize`: stop running sequences.
- `StartSynchronization` passes `bRestartRequired = false`; code generation passes `true`.
- For saving, use `UEditorLoadingAndSavingUtils::SavePackages` with only the asset's package, and report failure as an error.
- `GetGameDataAssetInfo` uses `FApiKeyStorage::IsKeyExists`. Never load the key there. Do not log it.
- `AssetRegistry` and `UnrealEd` are already dependencies; check whether `EditorSubsystem` must be added to
  `CharonEditor.Build.cs`.

## 3. Python toolset

`init_unreal.py`:

```python
# Copyright GameDevWare, Denis Zykov 2026
"""Registers Charon's AI toolset and skill. Does nothing on engines or projects without the Toolset Registry."""

try:
    import toolset_registry  # noqa: F401 - must come first, it is missing before UE 5.8 or when the plugin is off
except ImportError:
    pass
else:
    from charon_unreal import skills  # noqa: F401 - importing registers the skill
    from charon_unreal import toolsets

    toolsets.registration.register()
```

`charon_unreal/__init__.py` holds only a docstring. `charon_unreal/toolsets/__init__.py`:

```python
from toolset_registry.registration import Registration

from charon_unreal.toolsets import charon

registration = Registration([charon.CharonTools])
```

`charon_unreal/toolsets/charon.py`:

```python
import unreal

import toolset_registry


def _tool(mode):
    """Declares the access mode where the engine supports it (UE 5.9), and falls back to a plain tool (UE 5.8)."""
    modes = getattr(unreal, 'ToolAccessMode', None)
    if modes is None:
        return toolset_registry.tool_call
    return toolset_registry.tool_call(mode=getattr(modes, mode))


def _charon():
    subsystem = unreal.get_editor_subsystem(unreal.CharonEditorSubsystem)
    if subsystem is None:
        raise RuntimeError('The Charon editor module is not available.')
    return subsystem


def _started(status):
    if not status.operation_id:
        raise RuntimeError(status.error)
    return status


def _known(status, operation_id):
    if not status.operation_id:
        raise ValueError(f"Unknown operation '{operation_id}'. Operations are forgotten when the editor closes.")
    return status


@unreal.uclass()
class CharonTools(unreal.ToolsetDefinition):
    """Connects Charon game data (.gdjs and .gdmp files) with Unreal assets: finds the data file behind a game data
    asset, reimports assets after their data changed, generates C++ classes from schemas, and synchronizes with a
    Charon server. Does not read or edit documents; use Charon's own MCP server on the data file for that."""

    @_tool('READ')
    @staticmethod
    def list_game_data_assets() -> list[unreal.CharonGameDataAssetInfo]:
        """Lists all Charon game data assets of the project.

        Returns:
            Assets with their data file and settings.
        """
        return list(_charon().list_game_data_assets())

    @_tool('READ')
    @staticmethod
    def get_game_data_asset(asset: unreal.GameDataBase) -> unreal.CharonGameDataAssetInfo:
        """Describes where a game data asset comes from and how its code is generated.

        Args:
            asset: The game data asset.

        Returns:
            The asset's data file, server connection and code location.
        """
        return _charon().get_game_data_asset_info(asset)

    @_tool('WRITE')
    @staticmethod
    def reimport_game_data(asset: unreal.GameDataBase, save: bool) -> None:
        """Reloads an asset from its data file. Enough after document changes; schema changes also need new C++ code.

        Args:
            asset: The game data asset.
            save: Whether to save the asset's package afterwards.
        """
        error = _charon().reimport_game_data(asset, save)
        if error:
            raise RuntimeError(error)

    @_tool('EXECUTE')
    @staticmethod
    def start_code_generation(asset: unreal.GameDataBase) -> unreal.CharonOperationStatus:
        """Starts generating C++ classes from the schemas of an asset, replacing previously generated files. Uses the
        server's data for connected assets. Once it succeeds the project must be built and the editor restarted, which
        also reimports the asset.

        Args:
            asset: The game data asset.

        Returns:
            The started operation, to be polled until it is no longer running.
        """
        return _started(_charon().start_source_code_generation(asset))

    @_tool('EXECUTE')
    @staticmethod
    def start_synchronization(asset: unreal.GameDataBase) -> unreal.CharonOperationStatus:
        """Starts updating an asset from its source. For a connected asset this REPLACES the local data file with the
        server's data and discards local edits.
        This should ONLY be called after getting explicit direction or permission from the user.

        Args:
            asset: The game data asset.

        Returns:
            The started operation, to be polled until it is no longer running.
        """
        return _started(_charon().start_synchronization(asset))

    @_tool('READ')
    @staticmethod
    def get_operation(operation_id: str) -> unreal.CharonOperationStatus:
        """Reports the state of a started operation. The first operation on a machine can take minutes because it
        downloads Charon.

        Args:
            operation_id: Id returned when the operation was started.

        Returns:
            The operation's current state and, if it failed, the error.
        """
        return _known(_charon().get_operation(operation_id), operation_id)

    @_tool('EXECUTE')
    @staticmethod
    def cancel_operation(operation_id: str) -> unreal.CharonOperationStatus:
        """Stops a running operation. Files it already wrote are kept.

        Args:
            operation_id: Id returned when the operation was started.

        Returns:
            The operation's final state.
        """
        return _known(_charon().cancel_operation(operation_id), operation_id)
```

Check first (Q1): register the toolset with only `get_game_data_asset` and inspect its schema with
`unreal.ToolsetRegistry.get_toolset_json_schema(CharonTools)`. If struct results are rejected, convert them to
`dict[str, str]` in one helper and change the annotations.

After editing Python, reload the package and run `ModelContextProtocol.RefreshTools`, then reconnect the client.
After editing C++ `UFUNCTION`s, restart the editor.

## 4. API key leak fix

In `FCharonCliCommandRunner::Launch`, and the same way in `FT4CommandRunner::Launch`:

```cpp
	TMap<FString, FString> PreviousValues;
	for (const auto& KeyValue : EnvironmentVariables)
	{
		PreviousValues.Add(KeyValue.Key, FPlatformMisc::GetEnvironmentVariable(*KeyValue.Key));
		FPlatformMisc::SetEnvironmentVar(*KeyValue.Key, *KeyValue.Value);
	}
	const bool bLaunched = FMonitoredProcess::Launch();
	for (const auto& KeyValue : PreviousValues)
	{
		FPlatformMisc::SetEnvironmentVar(*KeyValue.Key, *KeyValue.Value);
	}
	return bLaunched;
```

An unset variable becomes empty rather than unset on some platforms. Confirm that an empty `CHARON_API_KEY` is treated as
no key.
