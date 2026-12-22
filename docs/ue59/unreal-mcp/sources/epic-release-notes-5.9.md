# Epic: Unreal Engine 5.9 release notes, relevant parts

Notes from https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes?lang=en-US and the
announcement https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274 (posted 2026-12-10). Read 2026-12-22.

## AI and MCP (all Experimental)
- Unreal Assistant can connect to external agents over the Agent Client Protocol. Off by default.
- New toolsets: source control, World Partition and Data Layers, Game Features, Input, Navigation, MetaSounds, texture graphs,
  media, editor data storage, plus performance and UI toolsets. None is about generic data assets or third-party data.
- Python reaches more of the editor, and long-running operations can be awaited.
- MCP Client Toolset gained a **local stdio** transport. The editor starts an executable and talks JSON-RPC over stdin/stdout.
  The process stops when the editor closes. Configure under Editor Preferences > Agentic Workflows > MCP Toolset Servers:
  Transport "Local stdio", Exe Path, Args.
- `tools/call` can stream progress over SSE when the client accepts it and sends a progress token.
- Breaking rename: toolset `WidgetFinderToolset.WidgetFinderToolset` is now `WidgetFinder.WidgetFinderSubsystem`. It became an
  engine subsystem that is both the toolset and the public C++/Python API: the pattern to follow once 5.9 is our minimum.

## Python
Upgraded to 3.13.17; 3.11 packages retired. Keep Python code compatible with the 5.8 interpreter as well.

## Not found
No mention of `EditorStyle`, `HotReload` or `FAssetTypeActions` changes. The page is about 4,700 lines and was searched, not read
in full. Only a real 5.9 build proves compatibility.

The announcement also notes that installs made with a launcher older than 0.132.0 may contain only core components.
