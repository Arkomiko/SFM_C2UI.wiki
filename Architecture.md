# Architecture

The path from "where is Source Filmmaker?" to a frame on screen runs through five layers; each one knows only about the one below it.

1. **The bridge** (`Core/dev-kit/bridge_sfm`) finds the installation through Steam, reads `gameinfo.txt` and returns the content paths in the engine's order. `sfm.exe` is never launched.
2. **The virtual file system and the index** (`Core/Code/vfs.py`, `content_index.py`) layer those paths the way Source does: the first file found wins. The index is one SQLite file in `App/Cache`, so the walk over 70 000 files is paid once.
3. **The formats** (`Core/Code/formats`) read Valve's files with no third-party libraries: `.mdl` `.vvd` `.vtx` are a model, `.vmt` `.vtf` a material and its texture, `.dmx` a session, `.bsp` a map. Every reader is checked against the whole installation; a session is written back byte for byte.
4. **The session** is a graph of DMX elements. `animation.py` evaluates the channels at a moment in time, `operators.py` runs expressions and rig constraints, `flex.py` moves the faces, `pose.py` builds the bone matrices. Every edit goes through `editing.py` as an undoable command.
5. **The editor** (`App/Code`) turns that into a scene (`render/scene.py`) and draws it with its own OpenGL 3.3 renderer (`renderer.py`, `shaders.py`): session lights, lightmaps and the map's lighting — the picture is still far from SFM's and is being worked on. The panels (`ui/`) are the timeline, the session tree, the inspector, the graph editor and UE5-style docking.

Everything the program writes stays inside its folder: `App/User` for settings, `App/Cache` for the index and caches, `App/Temporary` for the log. `Core/` writes nothing and does not depend on Qt, so the engine and the tests run on bare Python; Qt and OpenGL are needed only by the window. The utilities in `Tools/` are built strictly on `Core/API` — that is how the API is proven good enough for third-party plugins.

## Project tree

```
C2UI_SDK/
├── README.md
├── Core/               engine: formats, virtual file system, index, bridges
│   ├── API/            the contract for the editor, tools and plugins
│   ├── Code/           engine: animation, operators, faces, editing
│   │   └── formats/    Valve readers: mdl vvd vtx vmt vtf dmx bsp
│   └── dev-kit/        SDK slots (empty) and bridges to installations
├── Launcher/           the launcher
├── App/                the editor: content library, renderer, window
│   ├── Code/           content library, window, settings
│   │   ├── render/     scene, OpenGL renderer, shaders, camera
│   │   └── ui/         timeline, session tree, inspector, graph editor, docking
│   ├── Data/           program resources, read-only
│   ├── User/           user data — never deleted
│   └── Cache/          content index, shaders, thumbnails
├── Tools/              localisation, UI tooling, plugins (later)
│   ├── Market Load/    plugin marketplace client (later)
│   ├── Localization/   authoring translations
│   ├── NewPlugins/     authoring plugins
│   └── UI/             themes and workspaces
├── Testing/            tests, byte-exact fixtures, one runner
│   ├── core/           the engine
│   ├── app/            the editor
│   └── fixtures/       fake installation, models, textures
└── GIT&DOCK/           README, readiness and licence in 32 languages
```

## Where things live

| Folder | Role | Writes |
|---|---|---|
| `Core/` | The engine: formats, virtual file system, content index, bridges, animation, operators, editing | nothing — read-only at runtime |
| `Core/API/` | The public contract; `App`, `Tools` and plugins import only this | — |
| `Core/dev-kit/` | One folder per external thing: `bridge_sfm`, `bridge_steam`, `bridge_workshop`, `bridge_gmod`, and empty SDK slots (Valve's files are never committed) | — |
| `App/` | The editor. Contains only folders by design | `App/User` (settings — never deleted), `App/Cache` (index, shaders, thumbnails), `App/Temporary` (log, cleared on start) |
| `Tools/` | Utilities built strictly on `Core/API`: launcher, localisation, plugin authoring, marketplace client, themes | — |
| `Testing/` | Tests for the engine and the editor, plus shared fixtures (a fake installation, small models and textures) | — |
| `GIT&DOCK/` | The README, readiness pages and licence in 32 languages, and the images they use | — |

## Rules the code keeps

- **Portable.** Nothing is written outside the application folder; delete it and no trace remains.
- **Never drives SFM.** No process to manage, no window to hook: the installation is read as a content pack.
- **Formats verified, not assumed.** Every reader is checked against a real installation; where a format does
  something surprising, the code says so.
- **Exact saves.** A session read and written back unchanged is the same file.
- **Engine without dependencies.** `Core/` and the tests run on bare Python; Qt and OpenGL are needed only by the window.
