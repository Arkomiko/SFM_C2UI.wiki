# C2UI — Custom to User Interface

> **Development is paused.** The repository stays open: the code, the documentation and the history are all
> here, and everything described works as described. The readiness figures, the issues and the roadmap reflect
> the state at the moment of the pause.

**The Source Filmmaker editor in a modern shell.** C2UI mounts an installed Source Filmmaker as a content
library, reads its models, materials, textures, maps and sessions in their own formats, and edits them with its
own engine. `sfm.exe` is never launched, and every session round-trips byte for byte. The viewport draws with an
own OpenGL renderer whose picture is still far from SFM's — that is the work in progress.

| | |
|---|---|
| Status | **paused** · pre-alpha · overall readiness **23 %** · 398 tests |
| Platform | Windows · Python 3.13 · Qt 6 / PySide6 · OpenGL 3.3 core |
| Front page | [README](https://github.com/Arkomiko/SFM_C2UI#readme) in 32 languages ([English](https://github.com/Arkomiko/SFM_C2UI/blob/main/GIT%26DOCK/README/EN-en.md)) |
| Licence | [C2UI licence](https://github.com/Arkomiko/SFM_C2UI/blob/main/GIT%26DOCK/LICENSE/EN-en.md) — free for personal and non-commercial use |

## Pages

- [[Architecture]] — the five layers from "where is SFM?" to a frame on screen, and the project tree.
- [[Formats]] — what each Valve format holds and how C2UI reads it: `.mdl` `.vvd` `.vtx` `.vmt` `.vtf` `.dmx` `.bsp`.
- [[Readiness]] — every area with its percentage, what works and what does not yet.
- [[Roadmap]] — milestones and the issues under them.
- [[Launcher]] — the window the project starts from, its three buttons, and why it is Russian for now.
- [[Running and testing]] — start the editor, run the tests, keyboard and camera.
- [[Licence]] — the C2UI licence and the plugins & addons licence.

## In one picture

```
  ┌──────────────┐                       ┌──────────────────────────────┐
  │   C2UI       │ ──── "where's SFM?" ─▶│  SourceFilmmaker/game/       │
  │              │                       │    usermod/gameinfo.txt      │
  │  own UI      │ ◀────── mounts ───────│    tf/  hl2/  tf_movies/ …   │
  │  own render  │       read-only       │    models/ materials/ dmx    │
  └──────────────┘                       └──────────────────────────────┘
```

## What makes it different

- **Portable.** Nothing is written outside the application folder: settings under `App/User`, caches under `App/Cache`, scratch under `App/Temporary`. Delete the folder and it is gone.
- **Never runs SFM.** No process to drive, no windows to hijack. The installation is read like a content pack.
- **Formats verified, not assumed.** Every reader was checked against the real installation; where a format does something surprising, the code says so.
- **Saving is exact.** A session read and written unchanged is the same file.
- **The engine has no dependencies.** `Core/` and the whole test suite run on a bare Python; only the window needs Qt and OpenGL.
