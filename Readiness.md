# Readiness

Overall readiness for a release: **60 %** (381 tests). Percentages are estimates against what
Source Filmmaker can do. The same numbers drive the README in every language and the issue for each area.

| Area | Readiness | Status | Issue | What works · what does not yet |
|---|---|---|---|---|
| Finding and mounting SFM | **100 %** | ✅ done | [#2](https://github.com/Arkomiko/SFM_C2UI/issues/2) | Steam registry → `libraryfolders.vdf` → the search paths of `gameinfo.txt`, in the engine's own order. Six mounts on a stock install. Nothing is written outside the application folder. |
| Content index | **100 %** | ✅ done | [#3](https://github.com/Arkomiko/SFM_C2UI/issues/3) | 70 199 files in 1.1 s cold / 0.02 s warm; overrides between mounts resolved exactly as the engine does. |
| Models — `.mdl` `.vvd` `.vtx` | **100 %** | ✅ done | [#4](https://github.com/Arkomiko/SFM_C2UI/issues/4) | Versions 44, 48, 49. Skeleton, meshes, every level of detail, body groups. 1 500 models loaded, 0 failures. |
| Materials — `.vmt` | **100 %** | ✅ done | [#5](https://github.com/Arkomiko/SFM_C2UI/issues/5) | All 19 554 shipped materials parse; `patch`, DX-level blocks, proxies. |
| Textures — `.vtf` | **100 %** | ✅ done | [#6](https://github.com/Arkomiko/SFM_C2UI/issues/6) | Versions 7.0–7.5, DXT1/3/5 and every uncompressed format, cubemaps, mips. DXT goes to the GPU without decoding. |
| Sessions — `.dmx` | **100 %** | ✅ done | [#7](https://github.com/Arkomiko/SFM_C2UI/issues/7) | Binary 1–5 and KeyValues2. Every session and particle file in the install writes back **byte for byte**. |
| Session on screen | **80 %** | 🟡 in progress | [#8](https://github.com/Arkomiko/SFM_C2UI/issues/8) | Shots and sound tracks on a timeline, the element tree, each shot's scene through its camera, the shot's map. Not yet: particles, sound. |
| Animation | **85 %** | 🟡 in progress | [#9](https://github.com/Arkomiko/SFM_C2UI/issues/9) | Channels and logs evaluated at the cursor; scrub and play. Bones, cameras and visibility follow the session. |
| Faces | **90 %** | 🟡 in progress | [#10](https://github.com/Arkomiko/SFM_C2UI/issues/10) | Flex controllers, the compiled rules and vertex animation — characters talk and emote. Not yet: wrinkle maps. |
| Rigs | **60 %** | 🟡 in progress | [#11](https://github.com/Arkomiko/SFM_C2UI/issues/11) | Expressions, point/orient/parent/aim constraints, two-bone IK. Not yet: the full operator dependency graph, rig creation. |
| Editing | **60 %** | 🟡 in progress | [#12](https://github.com/Arkomiko/SFM_C2UI/issues/12) | Click to select, a move/rotate manipulator, an inspector for any attribute, a key at the cursor, undo/redo, byte-exact save. |
| Motion editor | **50 %** | 🟡 in progress | [#13](https://github.com/Arkomiko/SFM_C2UI/issues/13) | A time selection with hold and falloff on the ruler; an edit spreads over it as in SFM. Not yet: presets, layers. |
| Graph editor | **70 %** | 🟡 in progress | [#14](https://github.com/Arkomiko/SFM_C2UI/issues/14) | Curves of every log driving the selected element: X/Y/Z, pitch/yaw/roll, scalars. Keys drag in time and value with a live preview, double-click inserts, Delete removes; the time axis is the timeline's. Not yet: tangents and curve types, scaling a group of keys. |
| Panel docking | **80 %** | 🟡 in progress | [#15](https://github.com/Arkomiko/SFM_C2UI/issues/15) | Drag panels onto a compass of targets with a preview, as in UE5 and Visual Studio. Not yet: saved layouts, themes. |
| Source shading | **75 %** | 🟡 in progress | [#16](https://github.com/Arkomiko/SFM_C2UI/issues/16) | Session lights (DmeProjectedLight): frustum, Source's attenuation, fade to maxDistance; half-lambert, $lightwarptexture, phong, $rimlight, $selfillum. The map's world by its lightmaps; models lit by the map's ambient cubes and world lights. Not yet: shadows, gobo textures, $bumpmap, $envmap. |
| Maps — `.bsp` | **70 %** | 🟡 in progress | [#17](https://github.com/Arkomiko/SFM_C2UI/issues/17) | Versions 19–21: world geometry, displacement terrain, brush entities, static props, the map's own pak materials, lightmaps, the skybox around the camera. Frustum culling. Not yet: water, prop_dynamic. |
| Rendering to image and video | **70 %** | 🟡 in progress | [#18](https://github.com/Arkomiko/SFM_C2UI/issues/18) | PNG/TGA sequences and AVI/MP4 movies from the session: the whole session, the current shot or a range; presets; File → Export, Ctrl+E. Not yet: sound in the movie. |
| Plugins `.c2plg` | **0 %** | ⬜ planned | [#19](https://github.com/Arkomiko/SFM_C2UI/issues/19) | Not started. |
| Themes and workspaces | **0 %** | ⬜ planned | [#20](https://github.com/Arkomiko/SFM_C2UI/issues/20) | Deliberately later: one look until the editor has something worth theming. |

**Not ready for release.** The foundation — every file format SFM uses, read correctly and verified against the whole installation — is in place and tested, and a session can be opened, played, changed and saved. What is missing is the *comfort* of working: the graph editor, Source shading, maps, export. No version number until an animator can do a day's work in it.
