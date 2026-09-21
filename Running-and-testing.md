# Running and testing

Requires Windows, Python 3.13 and a Source Filmmaker installation.

```bash
git clone https://github.com/Arkomiko/SFM_C2UI.git
cd SFM_C2UI
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r Tools/Launcher/requirements.txt
.venv/Scripts/python.exe Tools/Launcher/c2ui.py
```

On first start it looks for SFM through Steam; if it cannot find it, it asks. <kbd>Ctrl</kbd>+<kbd>O</kbd> opens a session, <kbd>Space</kbd> plays, <kbd>C</kbd> looks through the shot camera, <kbd>T</kbd>/<kbd>R</kbd> move/rotate, <kbd>M</kbd> the motion editor, <kbd>G</kbd> the graph editor, <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes, <kbd>Ctrl</kbd>+<kbd>S</kbd> saves. The camera works as in SFM: right button looks around, with it held <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> <kbd>Z</kbd><kbd>X</kbd> fly (<kbd>Shift</kbd> faster), middle pans, the wheel dollies, <kbd>Alt</kbd>+left orbits. Clicking a character picks the bone under the cursor (or its rig handle). Panels are dragged by their title. The tests need nothing at all:

```bash
python Testing/run.py                 # everything
python Testing/run.py core            # one folder
python Testing/run.py core/test_vfs   # one module
```

## Keys

| Key | Does |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Open a session |
| <kbd>Space</kbd> | Play / pause |
| <kbd>C</kbd> | Look through the shot's camera |
| <kbd>T</kbd> / <kbd>R</kbd> | Manipulator: move / rotate |
| <kbd>M</kbd> | Motion editor |
| <kbd>G</kbd> | Graph editor |
| <kbd>F</kbd> | Frame the selection |
| <kbd>W</kbd> | Wireframe |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Undo / redo |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Save |

## Camera (as in SFM)

| Mouse | Does |
|---|---|
| Right drag | Look around |
| Right held + <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> <kbd>Z</kbd><kbd>X</kbd> | Fly (<kbd>Shift</kbd> faster) |
| Middle drag | Pan |
| Wheel | Dolly |
| <kbd>Alt</kbd> + left drag | Orbit |
| Left click | Pick the bone under the cursor (or its rig handle) |

## Where it writes

| Folder | Holds |
|---|---|
| `App/User/Settings` | `settings.json`, including the path to the installation |
| `App/Cache/content` | The content index (SQLite), rebuilt only when a mount changes |
| `App/Temporary` | The log; cleared on start |

Nothing is written anywhere else.
