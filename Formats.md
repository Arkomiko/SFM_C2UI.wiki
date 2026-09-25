# Formats

All readers live in [`Core/Code/formats`](https://github.com/Arkomiko/SFM_C2UI/blob/main/Core/Code/formats) and use only the standard library.
They understand the files, not the game that shipped them, so every bridge shares them. Reading is bounds-checked
(`binary.py`): a truncated or foreign file becomes a reported error, never a crash.

## Models — `.mdl` `.vvd` `.vtx`

A Source model is three files compiled together.

| File | Holds | Notes |
|---|---|---|
| `.mdl` | Skeleton, body parts, mesh table, material names, flex controllers and rules | Versions 44–49; SFM ships 48 and 49. No geometry at all |
| `.vvd` | Vertices: positions, normals, UVs, skin weights | Stored once for LOD 0; a fixup table says which runs each lower LOD keeps |
| `.vtx` | Which vertices form which triangles, per LOD, in strips | Every offset is relative to the struct holding it; vertex indices are indirections into the mesh |

The `.mdl` also carries a **skin table** — one row of texture indices per skin — which is what makes a BLU
character blue rather than red; `Model.material_for(mesh, skin)` resolves it and the scene passes each game
model's and static prop's skin through. `studio.py` zips the three files together and rejects a mismatched set
instead of drawing noise. Geometry is kept in flat
`array` buffers so the renderer hands them straight to a vertex buffer. 1 500 installed models load with 0 failures.

## Materials — `.vmt`

A KeyValues file naming a shader and its parameters. Three things are resolved before the parameters mean
anything: conditional blocks (`>=DX90`, `<DX90`, …), `patch` materials that include another and override keys,
and `Proxies` (animated parameters). A path that walks out of its folder (`/../../effects/invulnfx_red`, as the
Spy's invulnerable skins are named) is collapsed the way the engine walks it, and one that climbs out of the
content root is dropped. All 19 554 materials of a standard installation parse.

## Textures — `.vtf`

One image at several sizes, plus optional frames and cube faces, versions 7.0–7.5. Mipmaps are stored smallest
first, so the full-size image is at the end of the data. DXT1/3/5 blocks are kept as they are and uploaded to the
GPU as S3TC; everything else is decoded to RGBA. All stored mips are uploaded.

## Sessions — `.dmx`

Valve's Datamodel: a graph of elements, each with a type, a name, a GUID and typed attributes. Both encodings are
handled — **binary** versions 1–5 (sessions are binary 5, particle systems 2–5) and **keyvalues2** (text). Every
session and particle file of the installation writes back **byte for byte identical**, which is what makes editing
safe: a saved file is exactly what SFM would read.

Typed views over the elements (`Core/API/session.py`) give `Session`, `FilmClip`, shots, animation sets, channels
and logs without copying anything; reading an attribute reads the element, setting one writes it.

## Maps — `.bsp`

Versions 19–21 (Team Fortress 2 and SFM's own). What the editor takes from a map is what SFM shows of it: world
faces with their materials and polygons, displacement terrain, brush entities, static props, the embedded pak
lump (materials the map carries itself), lightmaps, and the lighting data — ambient cubes from the leaves and world
lights (sun, point, spot) that light every model placed on the map. Not yet: the skybox, water, `prop_dynamic`.

## KeyValues — `gameinfo.txt` and friends

`keyvalues.py` reads KV1, the text format behind `gameinfo.txt`, `.vmt`, soundscripts and most loose Valve data.
Duplicate keys are meaningful (a `SearchPaths` block repeats `Game` once per mount), so entries stay an ordered list.
