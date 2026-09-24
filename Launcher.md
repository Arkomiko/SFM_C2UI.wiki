# The C2UI launcher

`Launcher/` is what the project is started from: a small dark window with a title, one line of description and three buttons. It builds into a single executable that needs no installed Python, and it finds the project by itself — walking up from wherever it sits until it sees `App`, `Core` and `Launcher` together.

![The launcher](https://github.com/Arkomiko/SFM_C2UI/raw/main/GIT%26DOCK/assets/launcher.png)

> **The launcher's interface is in Russian only for now — a temporary solution.** The title, the description and
> the button captions are hard-coded; translations arrive with the editor's localisation (`Tools/Localization`)
> when the launcher is rewritten for a finished App. This page exists in 32 languages under
> [`GIT&DOCK/LAUNCHER`](https://github.com/Arkomiko/SFM_C2UI/blob/main/GIT%26DOCK/LAUNCHER/EN-en.md).

## The three buttons

| Button | Does |
|---|---|
| `Запустить Core` | Starts the editor — the C2UI window with its viewport, timeline and panels. |
| `Запустить App` | Greyed out: there is no separate App yet. |
| `Выйти` | Closes the launcher. |

## Running from source

Windows, Python 3.13 and an installed Source Filmmaker are needed.

```bash
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r Launcher/requirements.txt
.venv/Scripts/python.exe Launcher/launcher.py
```

Building the single file `Launcher/Launcher-C2UI.exe` (not kept in git — it is rebuilt from source):

```bash
.venv/Scripts/python.exe -m pip install pyinstaller
.venv/Scripts/python.exe Launcher/build_exe.py
```

## The engine without the editor

`Launcher/core.py` starts `Core` on its own: it mounts an installation, indexes it and gives a small shell over the engine — models, materials, textures, maps, sessions and their evaluation. Temporary as well: once App can run headless, the editor becomes the single entry point.

```bash
python Launcher/core.py
python Launcher/core.py model models/player/hwm/heavy.mdl
python Launcher/core.py map afd_warehouse
python Launcher/core.py eval <session.dmx> 6.0
```

## What changes later

- The window is rewritten when App exists, with its look and its translations.
- The “Запустить App” button starts working.
- `core.py` goes once the editor can be started without a window.
- The built `.exe` is attached to GitHub releases.
