# Epic: Using Python with AI Agents

Notes from https://dev.epicgames.com/documentation/unreal-engine/using-python-with-ai-agents-in-unreal-engine (5.9), read
2026-12-22. Requires the Python Editor Script Plugin.

## Toolset layout
Put a module in any plugin's `Content/Python`. Epic's example is GeometryToolset
(`Engine/Plugins/Experimental/Toolsets/GeometryToolset/Content/Python/geometry_toolset/`).

```python
@unreal.uclass()
class GeometryTools(unreal.ToolsetDefinition):
    """When an agent should use this toolset."""

    @toolset_registry.tool_call(mode=unreal.ToolAccessMode.WRITE)
    @staticmethod
    def ...
```

Registration:

```python
# geometry_toolset/__init__.py
from toolset_registry.registration import Registration
from geometry_toolset import geometry_ops
_registration = Registration([geometry_ops.GeometryTools])

# init_unreal.py
from geometry_toolset import _registration
_registration.register()
```

## Conventions
- Class docstring is the toolset description: say when to use it.
- Only methods with the `tool_call` and `@staticmethod` decorators are tools.
- Modes: `unreal.ToolAccessMode.READ`, `WRITE`, `EXECUTE`.
- Type hints define the JSON schema. Listed: `list[T]`, `dict[str, V]`, `set[T]`, and `T | None` for optional parameters.
  C++ struct types are not mentioned (plan question Q1).
- Google-style docstrings with `Args:` and `Returns:`.
- Raise exceptions for errors; they reach the client as tool errors.
- Tools can be `async def`. The page gives no example of awaiting custom work.
- Tests go in `<package>/tests/` and are registered in `init_unreal.py`:

```python
from _unittest_runner.unittest_runner_bridge import register_test_runner
register_test_runner('editor_toolset.tests', 'AIAssistant.Toolsets.EditorToolset')
```

- After a change: reload the module, run `ModelContextProtocol.RefreshTools`, maybe reconnect the client.

## Skills
`@agent_skill` from `toolset_registry.agent_skill` on a class deriving from `unreal.AgentSkill`. The docstring says when to
apply it, `instructions` holds the text. Discovered automatically once imported.

## Python already available to agents
`PythonScriptingTools` in `EditorToolset` has `execute_python`, plus API search tools. So once `UCharonEditorSubsystem` exists,
agents could call it even without our toolset, but would have to discover it themselves.
