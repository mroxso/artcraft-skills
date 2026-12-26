# Control protocol, MCP and CLI

Everything TextureCraft does is an engine command with a stable id (`layer.add.fill`,
`bake.run`, `edit.undo`, …). Agents and scripts reach the same commands four ways:

| Surface | Start it with | Use it for |
|---|---|---|
| Control channel | `texturecraft --control <port>` | Drive the running desktop app: commands, inspect, menus, screenshots |
| MCP server | `texturecraft-cli mcp` | AI agents (Claude Code, Claude Desktop, any MCP client): plain `mcp` in the open window while agents may use TextureCraft, or `--headless` with both roots ([setup](#setting-up-an-mcp-client)) |
| JSON-lines server | `texturecraft-cli serve [--port <port>]` | Scripts that keep one headless session open |
| CLI subcommands | `texturecraft-cli info/run/batch/bake/export/render/new` | One-shot jobs in shells and pipelines |

Programmatic calls never open dialogs: a command runs with its defaults. Only `ui.menu.invoke`
behaves like a menu click. `session.inspect` shows every layer, mask, effect, fill source and
painted tile count, so an agent can verify its work without a screenshot.

`project.rename {name}` sets the internal project name used by `$project` in export
templates and returns `{name}` with the trimmed value. The name must contain 1–128
characters after trimming and contain no control characters. Renaming is undoable.
Submitting the current name leaves history unchanged. The project file keeps its own name.

`effect.histogram {effect, channel?, bins?}` counts the values an effect reads (a levels
effect's input), so an agent can pick its input range from the data. `effect.move {effect,
index}` reorders an effect within its stack (0 = bottom) and `effect.duplicate {effect}` copies
one just above itself. `effect.moveUp {effect?}` / `effect.moveDown {effect?}` move the named (or
selected) effect one place and reply `{moved}` (false at that end). `effect.copy {effect?}` and `effect.cut {effect?}` put an effect on the
layer clipboard, and `effect.paste {layer?, target?}` adds it to another layer's content or mask.

On color content, `effect.add.levels` and `effect.set` accept `rgb` with `red`, `green`, or
`blue` entries. Each entry takes any of `inLow`, `inHigh`, `gamma`, `outLow`, and `outHigh`.
For example, `effect.set {"effect": 12, "rgb": {"blue": {"outLow": 0.15}}}` lifts the blue
shadows. Omitted fields keep their values and `"blue": null` resets blue. The top-level
handles still set the combined curve, applied after the three component curves. The
existing `clamp` setting applies to the combined and modified component curves.
`project.inspect` reports the component curves in `rgb` alongside the combined
`levels` array. Masks and scalar channels use the combined curve.

`layer.select {layers: [id], layer?}` selects several layers of one texture set at once (`layer`
is the active one), and `{layer, range: true}` / `{layer, toggle: true}` do what Shift+click and
Ctrl+click do in the Layers panel. `layer.select {layer, target}` takes `content`, `mask`, or
the ID of an effect on the layer or on the mask it draws with. `layer.select {all: true}`
selects every shown row of the active texture
set, including folder rows and layers in open folders. `{layer, toggle: true}` on the only selected
layer leaves nothing selected. `layer.visible {layers, layer}` gives every listed layer the
opposite of `layer`'s visibility (the Layers panel's eye uses `{layer}` and acts on that layer
only). `layer.group` puts the new folder at the place and in the folder of the topmost selected
layer, the others in stack order; `layer.duplicate` puts the copies in one block above the
topmost selected layer. Without `layer`, `layer.remove`, `layer.duplicate`,
`layer.group` and `layer.visible` act on every selected layer; each of them and `layer.move
{layers, above | index}` also take an explicit `layers` list. `session.inspect` lists the
selection as `selectedLayers` (top row first). A command that takes `layer` is checked against
the named layer of the active texture set, so it runs even with nothing selected.

`layer.layersAt {x, y, viewport?}` lists the layers laying something down where the mesh is under a
viewport point, top first (`{layers: [{layer, name, channels}]}`, in the shown channels).
`layer.pickAt {x, y, viewport?, layer?}` selects the top one, or `layer` if it is listed there.
Both commands skip hidden texture sets and respect solo. A folder instance is listed by its own
row, with the channels drawn by its source.
`layer.flatten {layer}` on a folder replies with a new fill layer above it holding the folder's
result as image resources, and hides the folder; it is refused for a texture set with several UV
tiles, for a visible folder holding an anchor point that a layer outside it reads, and for a
folder whose layers' blend modes go past a channel's range (an image would clip the result).
`layer.flattenInstances {layer?}` flattens every instance of the layer (or of an instance's
source), in every texture set, as `layer.flatten` does, in one undo step, and replies `{layers}`;
the source layer stays as it is.

`mask.export {layer?, path}` writes the layer's evaluated mask as a 16-bit grayscale PNG at the
texture set's resolution: black where the mesh does not cover the texture, with the orientation
of the exported textures (top row first). A UV-tiled set writes one file per tile, each at its
tile's size, with the tile number before the extension (`mask.1001.png`, `mask.1002.png`). The
result is `{files}`. A layer without an enabled mask is an error. The layer menu's Export mask to
file runs it; Copy mask to clipboard puts the same mask on the system clipboard as an 8-bit
grayscale image (the whole tile atlas for a UV-tiled set).

`file.exportTextures`, `export.plan`, the automation `textures.export` method and the MCP
`textures_export` tool accept `maps: [{map, enabled?, format?, bitDepth?, dithering?, size?}]`.
Each entry overrides that map's export settings. The `map` field is its index in the selected
template. A map's `size` in pixels overrides the export size. `enabled: false` leaves out a PSD layer
or suppresses a raster file while reserving its name. When several texture sets produce the same
name (ignoring case), programmatic and browser exports keep the first file and warn about later
duplicates. The desktop export window reports the collision before writing. Texture planning
rejects a selection that uses the same path as both a file and a folder before rendering.

`shaderParameters: true` writes `<project>_shaders.json` beside the textures with the shader
model, its settings and the names of the exported texture sets. An array of texture set
indexes selects which sets to list. The desktop command, headless `textures.export` and MCP
`textures_export` include a written sidecar in `files` and report a sidecar write failure in
`warnings` after writing the textures.

`file.exportTextures` with `usdAsset` also writes `<mesh>.usd` (binary USD, Crate) next to the textures: the whole mesh
(every texture set, whatever `ts` selects) with one UsdPreviewSurface material per texture set. A
material's inputs read the texture files the export planned for that set with its output template
(`usdAsset: true`: the sets, options and `reservedNames` of this command; a list of export params such as
`[{"ts": 0, "preset": "..."}, {"ts": 1}]`, not empty, every entry an object: each entry's sets, options and `reservedNames`, the way the export window,
which runs one command per texture set, passes the params of all its commands with the last one).
Bound inputs: `diffuseColor`, `roughness`, `metallic`, `normal`, `emissiveColor`, `opacity`,
`clearcoat` and `clearcoatRoughness`, each reading the `rgb`, `r`, `g`, `b` or `a` output of the
file that holds it; other maps (ambient occlusion, height, specular...) are not bound, a UDIM map that lost a tile to an earlier
set's file name or to an entry's `reservedNames` is not bound, a mesh with no materials gets one implicit `default` material bound to the Default set, and a texture set outside the export has
no textures. A file name is relative to the file (`./<file>`, with `<UDIM>` for UV tiles). A failure
to build or write it is named in `warnings` and the command still succeeds. The file is in `files`.

`file.exportTextures` with `materialX: true` also writes an OpenPBR `.mtlx` beside each texture
set's maps. It reuses compatible maps with OpenPBR names and writes dedicated maps for remaining
inputs with data. A named OpenPBR map explicitly disabled in `maps` stays disabled. Dedicated maps
use the effective size, padding and color space. A dedicated replacement for a named map keeps
its file settings where supported. PSD, JNG, PGM and WebP fall back to the OpenPBR template's PNG
format and bit depth. MaterialX uses OpenGL normals.

`reservedNames: [file names]` takes the basenames and `materialUdimPatterns` returned by earlier
`file.exportTextures` calls in the same export. The desktop window passes both when exporting
one set at a time. Comparisons ignore case. If a name is reserved, the command skips the file
and names it in `warnings`. Materials omit any map with incomplete tiles or a UDIM pattern
shared by different sets.

`format` accepts the export window's names (`bmp`, `jpeg`, `jng`, `pgm`, `png`, `targa`, `tiff`,
`hdr`, `exr`, `webp`, `psd`) and their extensions. `bitDepth: 32` selects floating point for
TIFF, EXR and HDR. `dithering: true` dithers 8-bit integer output with an ordered pattern, and
`export.plan` reports the effective setting and per-file dimensions (`size` and `sourceSize`, both in pixels).
Tiled files include their UV tile number in `tile` and, when available, their filename template
with a `<UDIM>` placeholder in `udimPattern`. These fields are null when they do not apply.
`export.preview` takes the same parameters plus `map` (an index into the template's maps) and
`side` (the maximum width or height, in pixels, capped at 512). It returns
`{width, height, channels, pixels}` for the first texture set named by `ts`, or null when the
set writes no file for that map. For a UV-tiled set the picture shows the atlas. HDR previews
list RGB without alpha. TIFF and WebP previews list RGB or RGBA when the encoder stores
luminance in three channels. PSD previews show the output layer's RGBA channels. The preview uses 8-bit values,
with sRGB colour channels and linear data channels. Texels outside the UV islands use the
channel defaults.
`padding: "diffusion"` dilates by
`dilation` texels and fills the remaining space with a smooth blend of the island colours.

Layered PSD: the maps written as `psd` are the layers of one `<mesh>_<texture set>.psd` per
texture set and UV tile (`<mesh>_<texture set>.<UDIM>.psd` for a tiled set), so the template's file
names don't name the file: they become the layer names, a `/` in one making layer groups. The
document name is sanitized like other file names and can be shortened or disambiguated (a
texture-set index suffix when two sets' names give the same stem, as "A B" and "A_B" do), so read
the actual names from `export.plan`. A PSD that would pass 30000 pixels a side or 2 GiB is left
out with a warning on the set's first other file (an error when it is the set's only file). In the
browser, estimates of a PSD's working buffers and of a batch's encoded PSD output are also bounded;
they don't bound the tab's total memory, as raster outputs and ZIP packaging use memory outside
them. MaterialX uses compatible companion maps for this format. USD omits their texture bindings and returns a warning.

`effect.set {effect, filter: "blur", radius: 5}` replaces a filter in place, preserving its
stack position, blend, opacity and visibility. Replacement filters start from defaults plus
the supplied parameters; naming the current filter instead edits it without resetting omitted
parameters. Default effect names follow the new filter, custom names remain, and an explicit
`name` overrides either. Only filter effects can be replaced this way, and masks reject
content-only filters. `filter.list` lists the available IDs; levels and material finishes
must be added separately with `effect.add.filter`. A successful replacement is one undo step;
a rejected replacement changes nothing.

Warp (`warp`) and Blur Slope (`blurSlope`) work on layer content or masks. Use these IDs with
`effect.add.filter` and `effect.set`, including when replacing a saved filter. They share
normalized `intensity` (0..1), `divider` (1, 10, 100, 1000), and `seed`.

- Warp accepts `warpMode: "warp" | "directional" | "multiDirectional"`. The directional
  modes take `angle` in degrees. Multidirectional Warp also takes `directions` (1, 2, 4)
  and `blendingMode: "average" | "min" | "max" | "chain"`.
- Blur Slope accepts `blendingMode: "blur" | "min" | "max"` and normalized `quality` (0..1).
- Both take `sourceMode: "defaultNoise" | "previousInput" | "customNoise"`, normalized
  `sourceBlur`, `sourceBalance` and `sourceContrast`, and `sourceTiling` (0.01..16).
  Source Tiling sets the noise frequency or repeats a sampled source within each UV tile.
  In Custom Noise mode, set the grayscale source through `layer.fill.set
  {effect, input: "customNoise", ...}`. Blur Slope can read an anchor through that slot.

For directional Warp, use `effect.add.filter {target: "content", filter: "warp",
warpMode: "directional", angle: 45, intensity: 0.05, divider: 1}`. To replace that effect,
use `effect.set {effect, filter: "blurSlope", quality: 0.5}`.

This changes the automation contract. `warp` uses normalized intensity, and the
`warpDirectional` and `slopeBlur` selectors return an unknown-filter error. Saved filter
settings still load as stored. Restore Defaults applies to the current catalog entries.

`edit.undo {steps?}` and `edit.redo {steps?}` go back or forward several steps at once (as far
as the history reaches); `edit.history` lists the steps done and the undone ones, next first. Step names are English; a stroke is named by tool and layer (`Paint on Rust`,
`Clone on Rust`, `Erase mask of Rust`).
Any command takes `merge: true` to fold its edit into the previous undo step when that step has
the same label: a drag that applies a value on every frame stays one step.

A colour param is `[r, g, b]` in linear 0..1, or `"#rrggbb"` in sRGB, which is converted to
linear. The same digits are two different colours: `"#c8102e"` is `[0.578, 0.005, 0.027]`, while
`[0.784, 0.063, 0.180]` (its hex digits over 255) paints the lighter `#e54776`. Pass a colour from
a design tool or a brand guide as hex. A single number is a linear grey.
For a colour selection, `effect.set` accepts only linear `[r, g, b]` arrays in its `colors` list.

`viewport.quickMask.toggleEdit` enables the quick mask if necessary and toggles editing.
`viewport.quickMask.clear` stops editing, discards temporary coverage and disables the mask.
`tool.clone.relative` keeps a source offset across strokes. `tool.clone.absolute` starts each
stroke at the selected source. See the [platform shortcuts](keyboard-shortcuts.md).


`tool.cloneSource {uv: [u, v]}` (or `{x, y}` for a point on the mesh, or `{clear: true}`) sets the
Clone tool's source. The source belongs to the active texture set: selecting another texture set
(`textureSet.select`, or `layer.select` of a layer in another set) clears it. `tool.brush
{cloneAligned}` (default `true`) chooses how later strokes use it: aligned keeps the offset the
first stroke fixed, so the source moves along with the brush; `false` makes every stroke start
sampling at the source point. Changing `cloneAligned` forgets the offset of earlier strokes.
`tool.brush` takes the alpha's shared parameters next to `alpha`: `alphaSizeX` and `alphaSizeY`
(5..100, percent of the stamp the alpha fills, default 100), `alphaRoundness` (0..100, only for the
procedural Round alpha: 100 is a circle, 0 a square), `alphaContrast` (1..8, 1 leaves the values
alone) and `alphaInvert` (swaps paint and no paint inside the stamp square). They apply to
procedural, library and imported alphas alike and are returned by `tool.brush` with the other
values. The alpha's rotation is the brush `angle`. The Projection settings of the Brush section go
through `tool.brush` too and come back with it: `angleFade` (`[from, to]` in degrees, 0..90: with
`backfaceCulling` on, faces turned further than `from` from the view fade out until `to`),
`screenSpace` (Size Space Viewport: the size follows the view instead of the object) and
`stampDepth` (0.05..4). `sizePressure` (default `true`) lets pen pressure shrink the size towards
`minSize`. Setting `sizePressure` to `false` removes pen-pressure scaling. In 3D, `jitterSize`
still varies stamp size independently.

`tool.brush {stampBlending}` controls coverage where stamps overlap within a stroke.
`normal` (default) composites each stamp over the existing coverage, `lighten` keeps the strongest
stamp at each texel, and `add` sums the coverage up to full coverage. Brush presets store this mode.

Bake mode applies an edit in Common Settings or Mesh Map Settings to the texture sets sharing that
group's settings: Common Settings, and each map's settings, are shared by any set of texture sets
(at first every set shares them). Each set keeps its own enabled mesh-map checkboxes and Include in
Bake flag. An edit reaches the sets sharing its group with only the fields it changed, so values
that differ elsewhere stay; Restore Defaults resets the whole parameter section across those sets.
With a range selected using Shift, the bake panels apply edits to that range. Selecting rows
leaves each set's Include in Bake flag and checked maps as they were.

`bake.sync {group: "common" | <map id>, ts: [indices] | "all"}` makes exactly these sets share the
group from now on; sets joining take the settings the group shares. `bake.copy {what: "settings" |
"checked" | "check", map?, from?, ts}` copies once: every setting with which maps are checked (or
one map's settings), which maps are checked, or checks one map; settings also reach the sets sharing a group with a target, while
checkboxes stay per set. Each is one undo step. `bake.settings` with `model` keeps each set's sync
membership. A `patch` containing `sync` is rejected. Use `bake.sync` to change membership.
For `bake.copy`, `from` takes a texture set index and `map` takes a mesh map ID. Omit either field
or pass `null` to use its default.

`bake.settings {ts: "all", patch: {maps: {ao: {parameters: {rays: {rays: 128}}}}}}` changes
only AO secondary rays. A `patch` uses the nested `BakeSettings` field names and named enum
values returned in the command's `model` result; omitted fields retain each set's values, and
`null` clears optional fields such as `common.resolution_height`. All targeted sets are validated
before the edit is applied as one undo step. `model` still replaces the complete settings;
when combined, `patch` follows `model`, then the flat command parameters apply. Omitting `ts`
still targets the active set. Pass `exactTargets: true` to `bake.settings` to edit the named sets
without updating their sync partners or changing group membership. When such a patch changes ray
distance units, it clamps an omitted distance per set if it exceeds the new limit. Changing
curvature distance units clamps an omitted sampling radius per set, including sync partners,
if that radius exceeds the destination limit.
A numeric `ao.maxDistance`, `thickness.maxDistance` or `bentNormal.maxDistance` overrides
the shared `maxDistance` for that map. With or without a patch, the resulting maximum must
reach the map's minimum distance on every target, even when that map is unchecked.
In scene units (Relative to Bounding Box off) the cage distances, Max Occluder Distance and the
curvature Sampling Radius reach at least what they reach relative to the bounding box on the
loaded mesh's longest side, and never less than 0.05, 10 and 1; the short `maxFrontal`,
`maxRear` and `maxDistance` forms are cut at those limits or at 1 (cage) and 10 (occluder),
whichever is larger. Switching the cage's `relative_to_bounding_box` converts each set's cage
distances that the call leaves out, sync partners included, so the cage stays where it was.
If a converted distance exceeds the new unit's limit, the patch is refused. Supply a distance
within the new limit to switch units and resize the cage in the same edit.
For Position, `positionOneAxis: true` keeps each set's existing single axis and switches an
All Axis set to X. Passing `false` switches each target to All Axis.

Pass `outputSizeLinked: false` to unlock the output size and keep each set's effective height.
Pass `true` to make each height follow its width. An explicit height goes in the nested
`common.resolution_height` patch.

Pass `invertMaps: true` to reverse each target's checked maps individually. If `maps` is
also supplied, inversion follows that selection. Pass `invertEnabled: true` to flip whether
each target set is checked for baking (the Baking list's Invert Checked Texture Sets).
`exactTargets`, `outputSizeLinked`, `positionOneAxis`, `invertMaps` and `invertEnabled` require
JSON booleans.

Settings passed to `bake.run` follow the default sync rules, while only the requested texture
sets bake. The settings and baked maps share one undo step.

Bake presets are saved settings in the UI state (Mesh Map Bakers > Presets). Loading one is
`bake.settings {ts: <index>, model: <the preset's settings>, preserveEnabled: true, preset: true}`.
With a Shift range, loading uses the selected indices as `ts` and sets `exactTargets: true`.
Apply to All Texture Sets uses `bake.copy {what: "settings", ts: "all"}` to copy the active set's
settings while keeping each set's Include in Bake flag and sync membership. Each action is one undo step.
When a bake started in the app ends, a toast counts the new maps and failed sets, and shows the
elapsed time. On failure, the toast can open the Log. The session log gets `Bake finished: N maps in T` and `Bake of texture set N failed: <error>`.

The bake texture-set list shows visibility eyes and expandable UV tile rows. Visibility affects
the viewport independently of bake inclusion. Its resolution menus edit the texture-set size
(`textureSet.resolution`) and individual tile overrides (`textureSet.tile.resolution`), independently
of Common Settings' bake Output Size. Overridden tiles display a resolution marked with an asterisk;
inherited tile resolutions appear only on hover or while their menu is open. Remove resolution
override hides the number and restores inheritance from the set, including when their current
sizes happen to match.

`textureSet.resolution` returns `{ts, resolution, height}`. Paint with a complete stroke history
is redrawn at the new size on texture sets without a UV tile layout. Other paint is resampled.

Baked maps use a uniform UV tile atlas: every selected tile receives the full bake Output Size,
including rectangular output sizes. Changing a texture-set or tile working resolution preserves
the stored bake pixels. Materials, mesh-map previews, and exports sample those pixels through
the working tile layout. Older project files load their baked pixels as-is without layout
conversion; rebaking restores correct mapping and detail.

`bake.tile.set {ts?, tile: 1002, enabled: false}`
excludes one UV tile; `textureSet.inspect` / `session.inspect` expose each tile's `bakeEnabled`.
Tile choices are saved and undoable. Unchecked tiles retain their previous baked pixels, resampled
if output size changes, or neutral values when no previous map exists. A running bake uses the
tile selection captured when its worker started. Sets with no checked tiles are skipped; their
geometry still contributes to occlusion when baking other tiles.

`view.solo {layer?, ignoreMask?}` shows one layer alone in the viewport, as if the other layers
of its texture set were hidden (`layer` defaults to the selected layer, `layer: null` ends the
solo; `ignoreMask: true` draws the layer, and the folders around it, at full coverage; other
texture sets are unchanged). It changes only the view: nothing enters the undo history, the
project file or an export (`file.exportTextures` and the CLI export the whole stack, then the solo comes
back), and removing the soloed layer ends it. `session.inspect` reports it as `solo`
(`{layer, ignoreMask}` or `null`).

### Texture sets

`textureSet.resolution {ts: 0, resolution: 512, height: 256}` resizes the working
texture set to 512 texels across and 256 down. Each side must be a power of two
from 128 to 8192. Omitting `height` makes the set square. A set with individual
UV tile resolution overrides must stay square. Export size overrides set the
width and preserve the texture set's aspect ratio.

`textureSet.settings {ts: 0, normalMixing: "replace", aoMixing: "none",
heightToNormal: "sharp", uvPadding: "3d"}` changes those four settings in one
undo step. `textureSet.inspect {ts: 0}` reports the size, settings and channels.
Island-edge padding is the default for new sets and for older sets without a
padding mode; sets saved with across-seam padding keep it.

`textureSet.channels {ts: 0, add: ["user0"]}` adds a stored, exportable channel.
Use `remove` to remove channels and `allSets: true` to apply the same edits to
every set. Inspect reports `shaded: false` for channels the viewport shader
does not use. `textureSet.channel.format {ts: 0, channel: "user0", format: "L8"}`
sets the composite format without lowering the precision of the painted layer
data. Float format selections currently store 16-bit precision.

## Control channel (desktop app)

```sh
texturecraft --control 7878
# stderr: texturecraft: control token written to <temp>/texturecraft-control-7878.token
```

Loopback TCP (`127.0.0.1` only), one JSON object per line each way. Requests are
`{"id", "method", "params"}`; replies are `{"id", "ok": true, "result"}` or
`{"id", "ok": false, "error"}`. Requests are limited to 8 MiB once authenticated (1 MiB before), replies to 8 MiB. The server is the framework's (`craft::automation::server`); a connection idle for 30 seconds is closed, and `texturecraft-cli mcp --bridge` reconnects once when that happens.

**Authentication.** The first request on every connection must be

```json
{"id": 0, "method": "auth", "params": {"token": "<token>"}}
```

The token is `TEXTURECRAFT_CONTROL_TOKEN` when that is set (16 to 1024 printable ASCII
characters; surrounding whitespace is ignored), otherwise a fresh random 256-bit token the app
writes to `<temp>/texturecraft-control-<port>.token` (`<temp>` is `%TEMP%` on Windows, `$TMPDIR`
or `/tmp` elsewhere). On Unix the file is created new and readable by its owner only; when an
existing file there cannot be replaced (another user's, in a shared `/tmp`), the control server
stays off: set `TEXTURECRAFT_CONTROL_TOKEN` instead. Clients (`texturecraft-cli mcp --bridge`)
only read a token file that is a regular file owned by them with no group or other permissions.

A connection must authenticate within 10 seconds. Any other first request, or a wrong token, is
refused and the connection closed. At most 16 connections are served at once. The `auth` reply is `{"id", "ok": true, "result": {"authenticated": true}}`.

Scripted runs (agents, recordings, tests) can set `TEXTURECRAFT_NO_PREFS` (any value) so the app
neither reads nor overwrites the user's saved layout and settings: it starts from the defaults and
keeps its state in a throwaway file.

| Method | Params | Result |
|---|---|---|
| `ping` | | `"pong"` |
| `command.run` | `{id, params?}` | the command's JSON result |
| `command.list` | `{filter?}` | `[{id, label, menu, shortcut, params, enabled}]` |
| `session.inspect` | | project, mesh (including `mesh.uvSets`, the working layout plus additional glTF or GLB UV sets), texture sets, layer stack, tool, camera, display, history, `memoryBytes` (paint, composites, band cache and UV geometry), `geometryBytes` (UV lookup, covered tiles and materialized display padding) |
| `ui.inspect` | | UI state, viewport rect, fps, bake progress (`baking`, 0..1), the running bake's stage (`bakeStatus`, e.g. "Baking Ambient Occlusion (2/4)") and live preview (`bakePreview`, see *Live bake preview*), toasts, `titleBar` (who draws the title bar this run: `app`, `integrated` on macOS, or `system`), `shaderCompile` (while GPU shaders compile: `done` and `total` of the round and whether the notice shows its first-time `hint`; null otherwise) |
| `ui.menu.list` | | the menu catalog: `{menu, submenu, label, id, shortcut, implemented, enabled, checked}` |
| `ui.menu.invoke` | `{id}` | behaves like a menu click (may open a window; `ui.resetUi` opens its question; `file.exportMesh` opens the Mesh Export Options prompt, whose Export asks for the file; `ui.view.export` opens the right bar's Export panel). `{"id": "ui.layout.apply", "name": "<layout>"}` switches to a legacy named panel layout (still accessible through assigned shortcuts) (panels only; mode, zoom and wireframes stay) and errors when no layout has that name. `ui.layout.save` still saves the active mode; `ui.layout.save.painting`, `ui.layout.save.rendering` and `ui.layout.save.baking` ask where to save only that mode's panels and view arrangement as a JSON file (without preferences or recent projects); loading preserves the other modes, `ui.layout.load` asks for one to load ("Load UI Layout"); `ui.toolbar.docks` and `ui.toolbar.tools` show or hide the right bar and the painting tools; the disabled Snooze Autosave button and the Resources Updater button (enabled while a project is open) stay visible when Tools is off; `ui.view.renderer` toggles the Renderer Settings panel (Rendering Mode only). `{"id": "ui.layout.swap"}` swaps the 3D and 2D views of the split layout (F4) |
| `ui.menu.invoke` id `project.sample` | `{id}` | File > Open Sample Project opens a picker for a `.tcraft` file. On desktop, it copies any missing bundled samples (currently `Material Ball.tcraft`) into `Samples` under the data folder and opens the picker there. If preparation fails, it shows an error and opens the picker without a start folder. In the browser, the picker uses local files. The direct `project.sample` engine command generates a sample for automation. |
| `ui.menu.invoke` id `ui.saveAsTemplate` | `{id}` | File > More Save Options > Save As Template opens a save dialog in the user templates folder. The choice supplies the file path and template name to `project.template.save`. `ui.saveReduced` (Save and Reduce File Size) is listed as not implemented and not enabled |
| `ui.menu.invoke` ids `ui.help.releaseNotes`, `ui.help.showLog`, `ui.help.exportLog` | `{id}` | Help > Release Notes opens the releases page in the browser; Help > Show Log opens the current desktop run's rolling `log.txt` in the system text-file handler; Help > Export Log exports the session log with each entry’s recorded UTC time, severity and source (a save dialog on desktop with a `Log_TextureCraft_<version>_<date>_<os>_<gpuMode>.txt` name, a download on the web) |
| `ui.menu.invoke` id `ui.wireframe` | `{id}` | Show mesh wireframe: shows or hides the mesh wireframe in the 3D and 2D views (the Display Settings check box). It has no menu entry and no default key; bind it in Settings > Shortcuts. The key bindings `camera.next` and `camera.previous` (Select next camera `>`, Select previous camera `<`) and `ui.mode.bake` (F8) run the same commands as before |
| `ui.reset` | | resets the panels, view settings and interface language without asking for confirmation. Other preferences and shortcuts stay |
| `ui.bake.start` | `{ts?: index \| [indices]}` (default: the sets ticked in Bake mode) | Opens Bake mode and bakes in the background like the Bake button: with live preview on, the 3D view shows the maps landing on the model as they finish (see *Live bake preview*). → the `bake.preview` state. Errors when a bake is already running or the current project is waiting for a bake or unsaved-changes decision about leaving |
| `ui.bake.cancel` | | Stops the running bake and restores the view mode the preview replaced (live preview off leaves the view as it is). Finished sets stay applied. Eligible maps from the current set are kept in one undo step (see *Live bake preview*) |
| `ui.set` | fields of the UI state, e.g. `{"layout": "Only3D"}`; `dock` is the panel layout, a craft-ui docking `Workspace` (`{version, layout: {root, floating}, hidden}`; `root` is a tree of `Split`, `Tabs` and `Stack` nodes over the panels `Viewport`, `Assets`, `TextureSetList`, `Layers`, `TextureSetSettings`, `Properties`, `Display`, `Shader`, `History`, `Log`, `BakingLog`, `MeshMapBakers`, `BakeMaps`, `BakeSettings`, `Export` and `Renderer` (a floating window holding one right-bar panel is that panel undocked); `hidden` lists where each closed panel was, so reopening it puts it back; a layout that does not read or has no docked `Viewport` becomes the default), `prefs` the settings (`{"language": "ja", "viewport_texture": 1, "brightness": "light", "accent": "blue"}`; missing fields take their defaults; `brightness` is `dark`, `mediumDark` (default), `mediumLight` or `light`, `accent` `copper` (default), `coral`, `blue`, `violet`, `green`, `amber` or `pink`, applied on the next frame; `system_title_bar` `true` has the system draw the title bar from the next start), `keymap` the custom shortcuts (`{"file.save": "F5"}`, `""` unbinds), `log_channel` the Log panel's tab (`General` or `Assets`) | `null` |
| `viewport.screenshot` | `{view?: "3d" \| "2d"}` | `{width, height, png}` (PNG, base64) |
| `ui.screenshot` | | `{width, height, png}` of the whole window, after the next frame |
| `ui.resize` | `{width, height}` | Sets the window's inner size in points (640–7680), leaving maximized state; for recordings and screenshots at a fixed size |
| `ui.find` | `{name, role?, within?, index?}` | The description of the control with that accessible name (its role, state, rect and value) from the window's accessibility tree (framework method) |
| `ui.click`, `ui.move`, `ui.drag`, `ui.wheel`, `ui.release`, `ui.focus`, `ui.key`, `ui.type`, `ui.ime`, `ui.capsLock` | the input's point, button, keys or text | Synthetic input through the real frame loop (framework methods); the reply waits until the input was handled |
| `ui.drop` | `{paths, hover_only?, x?, y?}` | Hovers files over the point and drops them, as a drop from the file manager (framework method). Refused on a held agent channel |
| `ui.pick` | exactly one of `{files: [path]}`, `{folder}`, `{save}`, `{cancel: true}` | Answers the file picker that is waiting (`ui.inspect` `pick` shows it). Paths are refused on a held agent channel |
| `ui.dialog.set`, `ui.dialog.confirm`, `ui.dialog.cancel` | `{dialog, field?, value?, fields?, choice?}` | Fills, confirms or cancels an open dialog by its id (`ui.inspect` `dialogs` lists them; framework methods) |
| `ui.banner` | `{key}` (`null` hides it) | Shows one of the fixed banners by key, for recordings and tests |
| `ui.pbr.open` | `{path}` or `{files}` | Scans a PBR texture folder or files and opens the PBR import dialog on the result (an error notice when nothing is found). Refused on a held agent channel |
| `ui.eyedropper` | `{bar}` | Arms the eyedropper of the colour bar with that persistent id (as `ui.find` lists it), as its eyedropper button does |
| `ui.export.drop` | `{output, channel, source}` | A source dropped on channel `channel` (RGB, R, G, B, A or L) of output map `output` of the export template being edited, as a drop on the swatch |
| `ui.update.status` | `{status: "available" \| "none" \| "error", version?}` | Starts an update check now that finds that answer, without the network (desktop only) |
| `ui.resources.check` | | Checks the project's resource files for changes now, as the Resources Updater does on its schedule (desktop only) |
| `debug.holdProgress` | `{kind, fraction}` | Holds the status bar's progress of `kind` at `fraction` (0 to 1, `null` for no fraction) until `{kind: null}` |
| `debug.holdPreviews` | `{on}` | `true` holds thumbnail and preview jobs, `false` lets them finish |
| `debug.previewGpuError` | `{id, error}` | Reports a GPU error from the preview device `id`, as a real one would show |
| `debug.renderFault` | `{kind: "gpuTrace" \| "cpuRender", error}` | The renderer fails with `error`, as a real failure would show |
| `debug.paintTest` | `{from: [x, y], to: [x, y], frames?: 120}` | Paints a straight stroke through the real frame loop (viewport pixels, one point per frame) for performance work |
| `debug.frames` | | Frame timing since the last call (then cleared): `{frames, intervalMs, uiMs, syncMs, logicMs}` each `{avg, p95, max}`; `syncMs` is compositing plus display tile conversion, `logicMs` input, control requests and scripted strokes before the UI is built; `worst` breaks down the slowest frame; `strokeEnd` lists the frame that committed a `debug.paintTest` stroke and the one after it (null without one) |

Window > Hide UI's menu id is `window.toggle_panels`. The old id `ui.hideUi` stays an alias for `ui.menu.invoke`, and a saved shortcut on it moves to the new id.

The empty-project menus keep Recent Projects openable with Clear disabled when the list is empty.
`ui.recent.clear` clears that list. More Save Options is disabled until a project is open.
Help > Shortcuts list opens Settings on its Shortcuts page. Window > Reset UI restores the
Assets, Layers, Properties, Texture Set List and Texture Set Settings panels and both toolbars.
It also restores Default (System Language).
Baking Log and the bake/render settings views are disabled without a project. Import resources
can open its dialog on desktop without a project; importing still requires an open project,
and the dialog explains that asset-library import is not available yet.

Settings > General > Recent Projects limit controls the retained history (default 10, range 0–100; 0 disables history). Automation uses `ui.set {"prefs":{"recent_projects_limit":10}}`. A lower limit trims the oldest paths immediately.

For glTF and GLB, `session.inspect` reports `mesh.uvSetLimitReached` when a primitive
reaches the reader's limit of eight UV sets. The source may have more sets than the reader
returned. `mesh.uvSets` counts the layouts available on the project's source mesh.
On project open, `mesh.omittedUvSets` counts additional decoded layouts that exceeded
the file work memory budget. TextureCraft logs a warning, keeps the working layout and
preserves the original mesh bytes. Reopen with more memory to load those layouts.

Example session:

```text
> {"id":0,"method":"auth","params":{"token":"3f9c…"}}
< {"id":0,"ok":true,"result":{"authenticated":true}}
> {"id":1,"method":"command.run","params":{"id":"layer.add.fill","params":{"color":"#336699","roughness":0.2}}}
< {"id":1,"ok":true,"result":{"layer":7}}
> {"id":2,"method":"command.run","params":{"id":"mask.add.black"}}
< {"id":2,"ok":true,"result":null}
> {"id":3,"method":"viewport.screenshot","params":{"view":"3d"}}
< {"id":3,"ok":true,"result":{"width":1210,"height":788,"png":"iVBORw0KGgo…"}}
```

### Live bake preview

A bake started in the app (`ui.bake.start`, or the Bake button) makes the mesh maps one after
another, in the `BakedMap` order of the set's enabled maps, and shows each one on the model as
soon as it is finished and padded: the 3D view displays the newest finished map raw (normals as
RGB, scalar maps as gray, ID maps as their colors), maps and texture sets not baked yet show their
neutral value, and the bake bar names the stage (`Baking Ambient Occlusion (2/4)`). Each map is a
bake of its own, so with a high poly the transfer rays are cast once per map; the pixels are the
same as a single bake's. `bake.run` and the CLI bake all maps at once and never show a preview.

The streamed maps are held by the session, not the document: nothing enters the undo history
until a texture set's bake is applied (one undo step); a cancelled bake applies the maps the set it was
baking had finished in one undo step. A changed output size, a replaced mesh, or a worker failure
discards the current set's partial results. Sets that finished before the cancel stay applied. When
the bake ends, is cancelled or Bake mode is left, the view mode that was in use comes back.
Bake setup overlays are hidden during the preview so they cannot cover the maps; their visibility
settings take effect again when the preview ends.
**Painting is paused while a bake is shown**: strokes and polygon fills fail with "Painting is paused while a bake
is shown. Cancel the bake or wait for it to finish."

`bake.preview` `{show?: "follow" \| "material" \| "map:<id>"}` reads and sets what the view shows
(also the control in the bake bar): `follow` (default) the newest finished map, `material` the lit
material, `map:<id>` one map pinned (neutral until it is baked). Picking a mesh map with
`viewport.view` during a bake pins it; any other view mode is kept for when the bake ends. Result,
also `session.inspect`'s `bakePreview`:

```json
{"active": true, "show": "follow", "shown": "ambientOcclusion", "newest": "ambientOcclusion",
 "restore": "Material", "keepsView": false, "stage": {"set": 0, "map": "curvature", "n": 3, "total": 4},
 "sets": [{"set": 0, "order": ["id", "ambientOcclusion", "curvature", "height"], "done": ["id", "ambientOcclusion"]}]}
```

With Settings > General > "Enable live preview baking process" off, a bake (and an automatic
rebake) leaves the view mode alone: `keepsView` is `true`, the view keeps showing the document's
maps until each set is applied, setup overlays stay, painting is still paused, and setting `show`
is an error.

`{"active": false}` when no bake is shown; setting `show` then is an error. Drive a bake with
`ui.bake.start` and poll `ui.inspect`'s `bakeStatus` / `bakePreview` (and `viewport.screenshot`)
until `baking` is `null`.

`bake.log` `{}` returns the latest bake map by map, as the Baking Log shows it (empty before the first bake).
A map's `state` is `waiting`, `baking`, `baked`, `failed` (with the error as `reason`) or `canceled`.
`highPolys` lists the high poly files of each set that bakes from them; a file's `state` is `waiting`,
`loading`, `loaded`, `failed` (with the error as `reason`) or `canceled`. `matching` lists each low poly
part with the high poly part it bakes from, then the high poly parts no set paired with; a `null` side is a part
with no partner. It is `null` when no set of the bake matches by mesh name:

```json
{"running": false, "maps": [{"textureSet": 0, "setName": "Body", "map": "normal", "state": "baked"},
 {"textureSet": 1, "setName": "Head", "map": "normal", "state": "failed", "reason": "texture set Head has no UV tiles selected for baking"}],
 "highPolys": [{"textureSet": 0, "setName": "Body", "file": "body_high.fbx", "state": "loaded"}],
 "matching": {"lowSuffix": "_low", "highSuffix": "_high",
  "pairs": [{"low": "Arm_low", "high": "Arm_high"}, {"low": "Strap_low", "high": null}]}}
```

Each texture set in `project.inspect` / `session.inspect` lists its out-of-date mesh maps as
`outOfDate`: map id → what changed since that map was baked, any of `lowPoly`, `highPoly`, `cage`,
`settings` (the bake settings every map shares, or the UV tiles baked) and `mapSettings` (the map's
own). The low-poly inputs include its tangent frame. For Opacity and material-color ID maps that
read the low poly's material, a change to the packed mesh file also counts as `lowPoly`.
Imported maps, and maps saved before this record existed, never show:
`"outOfDate": {"ambientOcclusion": ["mapSettings"]}`.

`bake.autoRebake` `{ts?, map: id | null}` turns on Auto-rebake for one mesh map of a texture set
(the active one by default), replacing its previous one, or turns it off with `null`; it is saved
with the project and shows as the set's `autoRebake` in `project.inspect`. While the desktop or web
app is in Bake mode, an auto-rebake map that goes out of date is baked again on its own in the
background, alone (with every checked map when the output size changed), once what it is baked
from has stopped changing for half a second; a change during that bake restarts it. A skew or cage stroke (`bake.skew.paint`, `bake.cage.paint`) on a set that
bakes from a high poly makes the app bake its auto-rebake map again only inside the stroke's UV
box and pads the result. Curvature, height, thickness, sets with multiple UV tiles, and resized maps bake
whole. The first `bake.skew.paint` stroke of a set (no skew map yet) turns Auto-rebake on for its
`normal` map when the set has none, in the stroke's undo step. The headless CLI does not rebake by
itself: run `bake.run` there.

A minimal client (Python, for illustration):

```python
import json, os, socket, tempfile
port = 7878
token = os.environ.get("TEXTURECRAFT_CONTROL_TOKEN") or open(
    os.path.join(tempfile.gettempdir(), f"texturecraft-control-{port}.token")).read().strip()
s = socket.create_connection(("127.0.0.1", port)); f = s.makefile("rw")
def call(method, params=None, _id=[0]):
    _id[0] += 1
    f.write(json.dumps({"id": _id[0], "method": method, "params": params or {}}) + "\n"); f.flush()
    reply = json.loads(f.readline())
    if not reply["ok"]: raise RuntimeError(reply["error"])
    return reply.get("result")
call("auth", {"token": token})
print(call("command.run", {"id": "layer.add.fill", "params": {"color": [0.8, 0.1, 0.1]}}))
```

The UI's `prefs.project_open_limit_gib` sets the maximum decompressed project data accepted on open
(default 8 GiB, minimum 1 GiB). Set it with `ui.set {"prefs":{"project_open_limit_gib":16}}`;
it takes effect before the next control request, without waiting for a frame, and persists with
the UI preferences. Individual entry limits still apply. This controls opening only, independently
of `prefs.reserved_cores` and `prefs.save_ram_percent` ("Cores kept for the UI" and "Max RAM for
file work"). Saving, export, PBR and mesh map imports, bakes and previews leave the kept cores free;
saving and the imports keep to the RAM share. Native texture export, including headless export,
uses it to size encoding batches and stages each batch to disk before encoding the next. A file
whose estimate exceeds the share runs on its own.
Settings bounds the reserved-core input to the available logical CPU count and shows the estimated
save budget in GiB beside the RAM percentage. The readout refreshes once a second from currently
available RAM; a save calculates its budget when it starts.

Other preferences set through `ui.set {"prefs": {...}}`: `language` (`""` follows the system
language), `work_threads` (worker threads for painting, baking and export; 0 uses every logical
CPU; read at startup), `undo_history_steps` (undo steps kept, default 200, 0 keeps every step),
`cache_budget_mib` (null, the default, is Auto: the rebuildable caches keep their maps while the
system has memory to spare and drop the least recently used across all caches when it gets tight
or they pass `save_ram_percent` of the system's memory. Auto uses a shared 256 MiB allowance
when native memory readings are unavailable. A number sets an explicit cap in MiB),
`rotation_speed` (default 2), `zoom_speed` and `wheel_speed` (default 1,
each from 0.1 to 10) with `zoom_inverse` and `wheel_inverse`, `zoom_axis` (`"vertical"` by default
or `"horizontal"`, for the 3D view's zoom drag and the Zoom navigation button in both views),
`gpu_raytracing` (false keeps bake rays on the CPU), `show_world_axes` (the 3D view's X, Y and Z
corner, default true) and `libraries`
(the folders the shelf scans for saved smart materials and masks). `live_preview_baking` enables
the automatic Bake mode map preview when the panel's Map Preview switch is also on, and lets a
bake or automatic rebake show each map in the 3D view as it finishes (off leaves the view alone).
`save_preprocessed_scene_files` (default true on native builds) keeps the prepared high polys'
ray trees in the `prepared` folder of `local_cache_directory`, so loading the same files again
starts sooner. Agent requests and `serve` skip this cache. `show_keyboard_helper` and `only_selected_material_when_painting`
are stored preferences for future use. Cooked material maps and packages for MaterialCraft go to
the `work` folder of `local_cache_directory`; an empty or relative path selects the app's per-user
cache directory, or the profile cache for Nightly.
For example, the `libraries` field can contain `[{"name": "Studio", "path": "/assets/studio"}]`.
Use an absolute path on the host running TextureCraft. To change one preference, read `state.prefs`
with `ui.inspect`, update that field and send the full `prefs` object to `ui.set`.
A `prefs` object without `language` sets the system language (`""`), the default.

## MCP server

`texturecraft-cli mcp` speaks MCP on stdin/stdout (stdout carries only protocol messages).

- **Open window** (plain `mcp`): while agents may use TextureCraft (Edit › Settings › AI Agents ›
  *Let AI agents use this window*; with the suite's `AI-MCP` flag, ArtCraft Launcher › Settings ›
  AI agents › *Let AI agents use Craft apps* naming TextureCraft instead), each tool call goes to the
  open window, which `mcp` finds by itself before every call: no port or token in the MCP client's
  configuration. See [Agents in the open window](#agents-in-the-open-window). While agents are off,
  the session works without a window (headless, below). While agents may use TextureCraft but it is
  closed, `--when-closed launch|headless|error` decides (with the `AI-MCP` flag also Edit › Settings ›
  AI Agents › *When TextureCraft is closed*, which `--when-closed` overrides): open TextureCraft and wait for
  it, work without a window in the agent folders (a `--read-root` or `--write-root` given to `mcp`
  replaces the agent folder for its direction), or answer with an error asking to open it. A
  session that went without a window (TextureCraft closed, or agents off) stays so until the MCP
  client restarts it, so the project doesn't move under the agent: restart the client after opening
  TextureCraft or turning agents on.
- **Headless** (`--headless`, or agents off): an in-process session that starts on the material ball (1024).
  Files are reachable only below the roots given at launch, as forward-slash paths relative to
  them: `--read-root <dir>` for `project_open` / `mesh_import` / `mesh_reimport` / `bake_mesh_add`,
  `--write-root <dir>` for `project_save` / `material_save` / `textures_export` / `mesh_export`
  (`--automation-read-root` / `--automation-write-root`, as in the other crafting apps, are the
  same flags). `--headless`, and plain `mcp` started while TextureCraft's own consent is off (or
  Allow Agent Control is off) without the `AI-MCP` flag, refuse to start unless both roots are set.
  With the flag plain `mcp` starts without them; while the launcher's switch keeps agents out it
  then has file access only below roots given to it, none without them. `..`, absolute
  paths, drive letters, device names and symlink or junction escapes are refused.
- **Bridge** (still works for now, but deprecated and going away in the next release; it says so on stderr): `--bridge <port>`
  forwards to a running `texturecraft --control <port>` (token from `--token`,
  `TEXTURECRAFT_CONTROL_TOKEN` or the app's token file). The path tools are unavailable there;
  `project_save` without a path invokes File › Save. It takes neither `--headless` nor
  `--when-closed`.

Through `command_run`, every `file.*` command but `file.close` and `file.removeUnused` (and
`file.reimportMesh` without a `path`) is refused, and so are `resource.status`, `resource.update` and `resource.relink` (they read
the files a project names) and any command given a `path` or `dir`, at the top level or in
a `files` entry (`resource.import`, `material.save`, `material.load`, `textureSet.meshMap.import`, …), in both modes: use the workspace tools below. `resource.text`
takes a font family, not a path: it reads only the system's font folders.

`file.close` leaves no project open: `session.inspect` then reports `projectOpen: false`, `command.list` marks every command but the project-independent ones as not enabled: the ones that open or create a project (`file.open`, `file.new`, `project.new`, `project.sample`), `project.inspect`, `project.autosaves`, `project.autosave.discard`, `viewport.frame`, `project.templates`, the `export.preset*` commands (`export.presets`, `export.preset.get`, `export.preset.save`, `export.preset.remove`) and the library and preset listings (`brush.preset.list`, `alpha.list`, `filter.list`, `material.list`, `mask.smart.list`, `text.fonts`), each still subject to its own enabled check. The rest are refused with "no project is open" until a project is opened or created. A `texturecraft --control` run starts with the sample project (an empty material ball with `--empty`); the app without `--control` starts with no project.

The desktop control channel accepts `rebuildUvs: true` on `file.new` to generate a new UV layout.
The default keeps a complete authored layout and unwraps meshes that need UVs, including on reopen.
With `rebuildUvs: true`, the project file saves the generated layout. Reopening or calling
`file.reimportMesh` without a path reuses it. Reimporting from a mesh file on disk rebuilds its UVs.

| Tool | Params | Notes |
|---|---|---|
| `session_inspect` | | The whole session as JSON |
| `command_list` | `{filter?}` | Command ids, labels, params docs, enabled now |
| `command_run` | `{id, params?}` | Any command by id |
| `command_batch` | `{steps: [{id, params?}]}` | Stops at the first error: `{completed, results, failed: {index, id, error}}` (a tool error) |
| `project_new` | `{mesh?, resolution?, name?, template?}` | Built-in mesh: material_ball, sphere, cube, rounded_cube, cylinder, torus, plane, crate; `template` names a project template (`project.templates`, listed as `{name, label, builtin, ...}`; the label the New project list shows is "Default (OpenPBR)", "<name> (starter_assets)" or "<name> (your_assets)", and `template` takes the name or the label) |
| `project_open` | `{path}` | `.tcraft` or a mesh file, relative to the read root |
| `project_save` | `{path?}` | `.tcraft` (appended if missing), relative to the write root |
| `mesh_import` | `{path, resolution?}` | New project from .glb/.gltf/.fbx/.dae/.usd/.usda/.usdc/.usdz/.abc/.obj/.ply/.stl; a .gltf's buffers and images and a loose USD layer's textures are read from its folder |
| `mesh_reimport` | `{path?, preserveStrokes?}` | Reimport the mesh from a file, or (no path) from the project's own copy; bridge mode supports only the latter |
| `mesh_export` | `{path, format?, recomputeNormals?}` | The mesh as obj, glb, usda, usdc or usdz below the write root; `recomputeNormals: true` writes smooth area-weighted normals on the exported copy (default false) (obj: its .mtl and textures, usda / usdc: textures next to it) → `{path, textures?}` |
| `bake_mesh_add` | `{path, cage?}` | Add a high-definition mesh for baking, or set the cage → `{name, meshes}` |
| `resource_import` | `{path}` | Image resource (png, jpg, tga, tif, bmp, webp, exr, hdr) → its name, for `layer.add.image` / `tool.stencil`, or as a mesh map instead of baking it: `textureSet.meshMap.set {ts?, map, image}` (`textureSet.meshMap.clear {ts?, map}` empties the slot); call it once per baked map file (the desktop app's `textureSet.meshMap.import`, which takes host paths, is refused through `command_run`) |
| `material_save` | `{path, layer?, name?}` | A layer or folder as a `.tcmat` smart material below the write root |
| `material_load` | `{path}` | Add a `.tcmat` smart material, a MaterialCraft `.mcmat` material or a `.mcraft` package above the selection |
| `textures_export` | `{dir, preset?, ts?, format?, padding?, size?}` | Writes files below the write root |
| `bake` | `{ts?, resolution?, maps?, cpu?}` | Mesh maps for generators and smart materials; rays on the GPU when there is one (`cpu: true`: on the CPU). Per-map ray settings (`ao`, `thickness`, `bentNormal`: rays, maxDistance, spread, distribution; AO ignoreBackface, selfOcclusion) are `bake.settings` parameters |
| `paint_stroke` | `{points, viewport?, color?, roughness?, metallic?, height?, size?, hardness?}` | Paint tool + brush material + `tool.stroke`; points in viewport pixels |
| `viewport_render` | `{view?: "3d" \| "2d", width?, height?, yaw?, pitch?, samples?, bounces?, cpu?}` | Headless: PNG image (at least 16 px a side; the viewport and the GPU path tracer up to the GPU's largest texture side, the CPU path tracer at any size that fits in memory); yaw/pitch in degrees for this render only; `samples` (1–16384) path traces the 3D view instead, on the GPU when it has compute shaders, else (or with `cpu: true`) on the CPU (no GPU needed) |
| `viewport_screenshot` | `{view?}` | Open window or bridge: the app's 3D or 2D view |
| `ui_screenshot` | | Open window or bridge: the whole window (downscaled to 2048 px) |
| `ui_inspect` | | Open window or bridge: UI state, with `agents` (`port`, `launchFlags`, `error`, `mcpFlag`, `allowed`) |
| `ui_menu_invoke` | `{id}` | Open window or bridge: a menu click |
| `agent_folders` | | Where the session opens and saves files: `{read_folder, write_folder, confined}` (each folder a path or `null`) |

Replies are capped: 8 MiB of JSON, 5 MiB per PNG, 256 batch steps. Stroke points and render
sizes share one space: the default render size is the session viewport (1280×800), so
`paint_stroke` points can be read straight off a `viewport_render` image.

Lasso fill is available as the engine command `tool.lassoFill` via `command_run` and the CLI.
Pass at least three `points` in viewport pixels (optionally with `viewport: [width, height]`)
or three `uvPoints` in texture coordinates. The command closes the loop, fills the selected
paint layer or layer mask with the current brush material or mask value, and returns
`filledTiles`. A fill makes one Undo step without changing the selected tool. Finish any
active brush stroke or Quick Mask edit first. This command does not add a toolbar gesture.

A typical agent run: `project_new {"mesh": "sphere"}` → `command_run layer.add.fill
{"color": "#336699", "roughness": 0.2}` → `bake {"resolution": 512}` → `command_run
mask.add.black` → `command_run effect.add.generator {"generator": "edgeWear"}` →
`session_inspect` → `viewport_render` → `project_save {"path": "ball.tcraft"}` →
`textures_export {"dir": "textures", "preset": "glTF PBR Metal Roughness"}`.

### Agents in the open window

Without the suite's `AI-MCP` flag, TextureCraft's own consent decides whether agents may use the
open window: Edit › Settings › AI Agents › *Let AI agents use this window* (`connectAgents` in the
settings folder's `agents.json`, off by default) lets them in, and *Allow Agent Control* off refuses
them either way. A file without `connectAgents`, also one an earlier version saved with a Control
Port, reads as off; only a saved `true` lets agents in. The page then shows where the link
stands. Only the person changes this: the Settings window's OK saves it, agent requests can't reach
the settings folder's files, refuse `ui.set` of preferences and have no clicks or keys to press OK. With the flag, the ArtCraft Launcher's *Settings › AI agents*
switch decides instead (the page then also sets the agent folders and what happens while
TextureCraft is closed). While agents are allowed, the window serves its control channel on loopback (`127.0.0.1`, Edit › Settings
› AI Agents › *Control Port*, 0 picks a free port) and publishes where in its settings folder
(`agent-connection.json`, beside `ui.json`: the port, its process id and the token file
`agent-control.token`, owner-only). Plain `texturecraft-cli mcp` reads that file before every tool call,
checks that the process is still running, and signs in with the challenge handshake: the window
first proves it holds the token, and the token itself never crosses the wire. When agents are turned
off, the server stops and the file goes, without a restart; a file a crashed run left behind is
removed at the next start. A Nightly profile and a run with `TEXTURECRAFT_NO_PREFS` take no agents;
with `--control` the launch options manage the control channel for the whole run. The consent and
*Allow Agent Control* govern this agent link only: `texturecraft --control <port>` starts its own
control server whatever they say, which the deprecated `mcp --bridge <port>` can use.

Agents open and save files only in the agent folders of Edit › Settings › AI Agents (*Folder agents
can open from*, *Folder agents can save to*, set there with the `AI-MCP` flag), or `Documents/ArtCraft/Agents/TextureCraft` for an
empty one; `agent_folders` names them. In the window:

- The path tools (`project_open`, `project_save`, `mesh_import`, `mesh_reimport`, `mesh_export`,
  `bake_mesh_add`, `resource_import`, `material_save`, `material_load`, `textures_export`) take
  forward-slash paths relative to those folders, as without a window. `project_save` without a path
  saves the project's own file only when it is in the save folder.
- The window itself refuses host paths in `command_run` (the same rules as above), File › Save and
  Save and Reduce File Size through `ui_menu_invoke`, `ui.set` of `prefs` (they name folders), and
  the commands that change files in the person's libraries (`brush.preset.store`, `.rename`,
  `.delete`, `export.preset.save`, `.remove`, `project.template.save`). Nothing in the settings
  folder is opened or written, even when an agent folder holds it.
- An agent doesn't replace or close a project with unsaved changes (`project_open`, `mesh_import`,
  `file.close`, `project.new`, `project.sample`): it saves first, or asks the person. While a bake
  runs these are refused too, as is `command.run` of `file.open`, `file.new`, `file.close`,
  `project.new` or `project.sample` on the `--control` channel: cancel the bake first
  (`ui.bake.cancel`), or ask the person. The window asks the person the same before it quits or
  replaces the project. An automatic rebake is not held for: it stops, and runs again the next
  time its map is out of date in Baking mode.
- Screenshots are downscaled to 2048 px a side, so a reply stays within the agent server's 8 MiB.

TextureCraft writes no MCP client configuration: register `texturecraft-cli mcp` as below. The
ArtCraft Launcher, where it is used, adds one `ArtCraft` entry for every Craft app instead.

### Setting up an MCP client

An MCP client starts `texturecraft-cli mcp` itself and speaks MCP with it on stdin/stdout; you
register the command. Install the CLI from the root of a checkout with
`cargo install --path apps/texturecraft-cli --locked` (it lands in Cargo's `bin` folder), or build
it with `cargo build --release -p texturecraft-cli` and use `target/release/texturecraft-cli`
(`.exe` on Windows) from there. Register it by its absolute path, so the client finds it whatever
folder it starts in.

**Without a window** (headless): `--headless` and both roots, absolute paths of folders that exist.
`mcp` refuses to start without both roots and reaches no file outside them.

```sh
claude mcp add texturecraft -- /abs/path/to/texturecraft-cli mcp --headless --read-root /work/project --write-root /work/project
```

**In the open window**: turn agents on in TextureCraft (Edit › Settings › AI Agents › *Let AI
agents use this window*; with the suite's `AI-MCP` flag the ArtCraft Launcher's switch instead, see
[Agents in the open window](#agents-in-the-open-window)), then register plain `texturecraft-cli mcp`,
no `--headless` and no roots. Tool calls go to the open window, found through
`agent-connection.json`; the agent folders hold its files. A session that went without a window
(TextureCraft closed, or agents off) stays so until the MCP client restarts it, so restart the client
after opening TextureCraft or turning agents on. While agents are off when it starts, plain `mcp`
works without a window and needs both roots; with the `AI-MCP` flag it starts without them (see
[MCP server](#mcp-server)).

```sh
claude mcp add texturecraft -- /abs/path/to/texturecraft-cli mcp
```

The same as a JSON entry (a project `.mcp.json`, or the client's own configuration file), here on
Windows, headless:

```json
{
  "mcpServers": {
    "texturecraft": {
      "command": "C:\\Users\\me\\.cargo\\bin\\texturecraft-cli.exe",
      "args": ["mcp", "--headless", "--read-root", "C:\\Users\\me\\Texturing", "--write-root", "C:\\Users\\me\\Texturing"]
    }
  }
}
```

For the open window, `args` is `["mcp"]`.

## Headless JSON-lines server

`texturecraft-cli serve` keeps one headless session open and answers the control channel's
envelope on stdin/stdout (no authentication: the caller started the process). With
`--port <port>` it listens on `127.0.0.1:<port>` instead, with the same `auth` handshake and
token rules as the app (a generated token goes to `<temp>/texturecraft-control-<port>.token`).
File access follows `--read-root` / `--write-root` as for MCP.

| Method | Params |
|---|---|
| `ping`, `methods`, `session.inspect` | |
| `command.run` | `{id, params?}` |
| `command.list` | `{filter?}` |
| `command.batch` | `{steps: [{id, params?}]}` |
| `project.open` | `{path}` |
| `project.save` | `{path?}` |
| `mesh.import` | `{path, resolution?, name?}` |
| `mesh.reimport` | `{path?, preserveStrokes?}` |
| `mesh.export` | `{path, format?, recomputeNormals?}` |
| `bake.mesh.add` | `{path, cage?}` |
| `resource.import` | `{path}` |
| `material.save` | `{path, layer?, name?}` |
| `material.load` | `{path}` |
| `textures.export` | `{dir, preset?, ts?, format?, padding?, size?, bitDepth?, dithering?, dilation?, normalFormat?, maps?}` |
| `render` | `{view?, width?, height?, yaw?, pitch?}` → `{width, height, png}` |

Brush preset operations are engine commands. Send each through `command.run` with the shown
`id` and `params`, for example `{"id":1,"method":"command.run","params":{"id":"brush.preset.list","params":{}}}`.

| `command.run` id | `params` and result |
|---|---|
| `brush.preset.list` | `{}` → `[{id, label, category, builtin}]`: the built-in brush presets, then the user's |
| `brush.preset.apply` | `{preset}`: a built-in sets the stroke and keeps the size; a user preset sets the whole brush (size too) and the painted channels |
| `brush.preset.store` | `{name, overwrite?}`: saves the current brush and painted channels as a user preset (desktop and trusted local CLI: a `.tcbrush` file in the data folder's `brushes` folder; browser and untrusted headless MCP/RPC: current session only); an existing name needs `overwrite: true`, built-in names are read-only |
| `brush.preset.rename` | `{name, to}` |
| `brush.preset.delete` | `{name}` |
| `brush.preset.save` / `brush.preset.load` | `{path}`: save the brush as a loose `.tcbrush` file; load a loose or named preset's stroke, keeping the current size and painted channels |

```sh
printf '%s\n' '{"id":1,"method":"command.run","params":{"id":"project.new","params":{"mesh":"torus"}}}' \
              '{"id":2,"method":"render","params":{"width":512,"height":512}}' | texturecraft-cli serve
```

## Resources Updater

An image resource read from a file remembers that file (its absolute path and modification time,
saved with the project): `resource.import {path}`, the images `file.importPbrFolder` stores unchanged
(not ORM channels split out, not archive entries), the images of `file.importMaterialX` and the files of
`textureSet.meshMap.import` (with their mesh map: an update resamples it while it still holds what the
old file gave it, so a bake or another image set over it since is kept). The shelf's Resources Updater
window lists the project's images and linked MaterialCraft packages. It checks image files when it opens, on
Refresh, twice a second while it stays open, once after a project opens and when the app gets the
focus back; a notice ("N resources changed on disk", with an Update button) appears when the set of
outdated resources differs from the last notice. A file whose size matches but whose time changed is
read once. Its verdict is kept until its size or time changes again. When the file has no usable
modification time, each check compares its contents.

| Command | Params and result |
|---|---|
| `resource.status` | `{}` → `{resources: [{name, status, path?, error?}], total, outdated}`; `status` is `outdated` (the file's size or contents differ from the resource), `missing` (the file is gone or unreadable, `error` says why), `upToDate`, `noSource` (made in the app or imported without a path) or `material` (the package of a linked MaterialCraft material, stored in the project without a source file); outdated first, then by name. An equal-size file is compared when its modification time changed or is unknown |
| `resource.update` | `{names?: [name]}` (default: every outdated resource) → `{updated, failed: [{name, error}]}`: reads the files again and replaces the resources' bytes and pixels under the same names, so every layer, mask and view using them recomposites; one undo step, none when nothing changed. A file that cannot be read fails alone; when none could be read the command is an error. Unknown names and resources without a file are refused |
| `resource.relink` | `{name, path}` → `{name, path}`: an image resource takes the image file's pixels (within the image import limits) and follows that file from then on; one undo step |

For linked fill layers, `material.link.cook` refreshes the separate cooked image maps from the stored package.

These commands read host paths stored in the project, so MCP and `serve` refuse them through
`command_run`; the desktop app's control channel and the trusted local CLI run them.

## PBR texture folders

`file.importPbrFolder` turns a folder, a `.zip` or a list of image files of PBR maps into one fill layer
(one undo step), the way `file.importMaterialX` does for a `.mtlx`. `file.scanPbrFolder` takes the same
`path` / `files` and reports what would be used without changing anything. Both are `file.*` commands, so
they run over the control channel and the CLI, not through MCP `command_run` (which refuses `file.*`
commands and host paths).

| Command | Params |
|---|---|
| `file.importPbrFolder` | `{path \| files, name?, normalFormat?: auto\|openGl\|directX, projection?: uv\|triplanar\|planar..., scale?, choose?: {map: file}}` → `{layer, name, maps, candidates, normalFormat, channels, resources, ignored, warnings}` |
| `file.scanPbrFolder` | `{path \| files, name?, normalFormat?, choose?, projection?, scale?}` → `{name, maps, candidates, normalFormat, ignored, channelsAvailable}` |

Maps are found by file name, case-insensitively, from the last known word in the name; resolution
(`2k`, `4096`), bit depth and other tokens are skipped:

| Map (`maps` key) | Words |
|---|---|
| `baseColor` | `basecolor`, `base_color`, `albedo`, `diffuse`, `diff`, `col`, `color`, `bc`, `basemap`, `maintex` |
| `roughness` | `roughness`, `rough`, `rgh` |
| `glossiness` (inverted into roughness; a roughness file wins) | `gloss`, `glossiness`, `smoothness` |
| `metallic` | `metallic`, `metalness`, `metal`, `mtl` |
| `normal` | `normal`, `nrm`, `nor`, `norm`, `normalmap`, `bumpmap`, a trailing `n` |
| `height` | `height`, `disp`, `displacement`, `hgt`, `bump` (weakest) |
| `ambientOcclusion` | `ao`, `ambientocclusion`, `ambient_occlusion`, `occlusion`, `occ` |
| `emissive` | `emissive`, `emission`, `emit`, `glow` |
| `opacity` | `opacity`, `alpha`, `transparency` |
| `orm` (split: R occlusion, G roughness, B metallic; separate files win) | `orm`, `arm`, `ao_rough_metal` |

- **Normal convention.** `gl` / `opengl` in the name is OpenGL, `dx` / `directx` is DirectX (the layer's
  normal source is flagged DirectX, so its green is flipped where it is sampled). With neither the map is
  OpenGL. `normalFormat: openGl|directX` forces every normal map; `auto` (the default) reads the name.
- **Ignored**: other files, dot files and `__MACOSX`, preview images (`preview`, `thumb`, `thumbnail`,
  `sphere`, `render`, `swatch`, `icon`), and maps with no channel here (cavity, curvature, specular...).
  Each is listed in `ignored` with the reason.
- **Several files for one map** (resolutions, formats, GL and DX): the OpenGL normal, then the highest
  resolution token, then the largest file wins. A programmatic call never asks; `candidates` lists the
  alternatives and `choose: {"baseColor": "file.png"}` picks one (the app's dialog shows a drop-down).
- **Where.** A folder's own files if they hold maps; otherwise the one sub-folder that does (several are
  an error that names them). The layer is named after the folder, archive or shared file-name prefix.
  The import reply's `name` is the created layer's unique name, including its numeric suffix.
  A blank `name` uses the same source-derived default as an omitted name.
- **Channels** the texture set doesn't have are skipped with a warning. Projection defaults to UV
  (`scale` 1); `projection: triplanar` is the option for models without good UVs.
- **Hostile input.** Links, pipes and devices are rejected as sources. Folder traversal is limited to
  four levels below the root; going deeper returns an error instead of a partial list. There is no
  limit on the number of files. Files, ZIP entries and the archive are read within the
  "Max RAM for file work" setting (Settings), even if a file grows while it is read. Decoded sources
  and outputs share the same memory budget; on the web, where available memory cannot be read, only a
  failed allocation stops an import. An image edge is at most 16384 pixels.
  Compressed inputs already held by the caller and existing project/GPU memory are outside that estimate.
  An image that exceeds the budget or cannot decode is skipped with a warning; if none decodes the
  import is an error that changes nothing. `maps` describes detection; `channels` and `resources`
  describe the successful import. Scan validates import options without decoding pixels.

In the app: drop a folder, a `.zip` or several map files on the window. The dialog shows the maps found,
lets you pick between candidates, set the normal convention and projection, and keep the material in the
library (shelf › Materials). A `.mtlx` added in File › Import Resources is imported as `file.importMaterialX`
does it.

## Smart masks

`mask.smart.list` lists the built-in smart masks and `mask.smart.apply {name, layer?}` replaces a
layer's mask with one. A user smart mask is a layer's mask saved as a `.tcmask` file (the `.tcraft`
container holding one layer with the mask): all effects with their parameters, painted pixels and the
images they read.

| Command | Params |
|---|---|
| `mask.smart.create` | `{layer?, path, name?}`: save the layer's mask (an instance without its own mask saves its source's) to `path` (`.tcmask` is appended if missing, folders are made); `name` defaults to the layer's name. Returns `{path}` |
| `mask.smart.apply` | `{path, layer?}`: replace the layer's mask with the one in a `.tcmask` file (one undo step; images it needs are added to the project, painted pixels are fitted to the texture set) |

In the app: right-click a layer > *Create smart mask* saves into the library folder next to the smart
materials (never over an earlier file), and the shelf lists it under *My smart masks* (Smart masks tab,
*Your assets*): click it or drop it on a layer. Like `material.save`, both forms with `path` are not
available through `command_run` on the MCP server, which rejects host paths.

## Geometry decals

`layer.add.decal {image, ...}` places an image as a decal and `layer.decal.set {layer? | effect?, ...}` edits
one (`command.list` shows every param). Three of them keep the image's look:

- `keepProportions: true` keeps the image's aspect (the decal's current ratio when it shows no image). A
  height (`size: 0.2`) sets the width; a `[w, h]` pair or no `size` sets the height from the width. It acts
  in that call only and is not saved: the desktop Properties panel's "Keep proportions" box (on for every
  decal) sends it with each Width or Height edit.
- `flipU` / `flipV`: mirror the image left to right / top to bottom inside the frame. They are saved with
  the decal (`flip: [u, v]`, left out while both are false, so older projects load and save unchanged).

`layer.add.decal {image, position?, normal?, up?, size?, rotation?, depth?, symmetry?, symmetryFlip?}`
places an image on the surface; `layer.decal.set` moves, resizes or turns it later. `symmetry`
(`x`, `y`, `z` or `off`) adds a mirrored copy on the other side of the mesh: the decal reflected
through the plane across the mesh center, perpendicular to that axis. The copy is part of the
decal, not a second layer, so it follows every later edit and is saved with the project.
`symmetryFlip` (`none`, `u`, `v`) additionally flips the copy's image (U swaps left and right,
V swaps top and bottom). `symmetryOffset` moves the mirror plane along the axis, in world units from the mesh center (default 0, kept within the mesh, as the brush symmetry's offset). With a copy on, each of the three params may be sent alone and keeps the others.
`session.inspect` shows the setting as `decal.symmetry` (`{axis: 0|1|2, flip, offset?}`, absent without
a copy).

## Camera bookmarks

Saved cameras (`Project.cameras`, stored in the `.tcraft` file) are the camera bookmarks.
`camera.add {name?}` saves the current view, `camera.list` lists them (`current` is the one the view
is at), `camera.select {index? | name?}` restores one, `camera.rename {index? | name?, to}` and
`camera.remove {index? | name?}` edit them. `camera.bookmark1` … `camera.bookmark9`
go to the first nine. Commands jump straight to the view; the desktop UI glides there over about a third
of a second.

## Framing the view

`viewport.frame {target?: "all" | "selection"}` points the camera at the bounding box of the whole mesh
(`"all"`, the default, F) or of the active texture set's geometry only (`"selection"`), keeping the
current angles. The orbit pivot (`camera.get` `target`) is the framed center, so `camera.orbit` and the
Alt+drag orbit turn around the object being painted even with a floor plane or other helper geometry in
the mesh. `viewport.frameSelection` is the same as `target: "selection"`; a set with no triangles
frames the whole mesh. Both return the camera like `camera.get`.
In the app, `viewport.frame` also resets the 2D view (pan, zoom and rotation), as F does, on the next 2D draw. This happens only when the layout is not `Only3D` and the mode is not `Rendering`; otherwise the previous pan, zoom and rotation stay. In a UV tile set the reset frames tile 1001, or the lowest tile when tile 1001 is absent. The engine alone has no 2D view state.

## Autosave copies

`project.autosaves {dir?}` lists the autosave copies, newest first: `path`, `name`, `modified`
(RFC 3339, UTC), `savedProject` (the project file the copy was made from; null for a project never
saved or whose path is unknown), `newer` (false once that file has been saved after the copy) and
`session` (the app run that wrote it, or null).
Listing returns an error if a copy’s path cannot be represented in JSON.
The desktop app lists its own `autosave` folder; elsewhere give `dir`. Automation clients are refused
`dir`, as every host folder; they are refused `project.autosaves` altogether, as without `dir` it reads
the window's own folder. Both commands work with no project open. Beside each copy the app keeps a
record named like it, with `.origin.json` in place of `.tcraft`, holding the saved project's path and
the run.

`project.autosave.discard {path, dir?}` deletes a copy and its record; it refuses anything that is
not a project file directly inside that folder. If another writer holds the name, retry after it
releases its claim. The recovery dialog also passes an internal `ifVersion` value so confirmation
only deletes the archive it offered. Automation clients are refused the command, as it takes a host path.

While it runs, the desktop app holds a lock on `<run>.running` in the autosave folder and deletes it
on a normal quit. If setup fails, the app tries to remove the incomplete marker and retries before
the next autosave. At startup, copies that are `newer` and were written by a run that left its marker
are offered in **Recover Unsaved Work**: Recover (`file.open`, as an unsaved project), Show in folder
and Discard. Copies left unanswered are offered again at the next start. Opening a saved project
in the desktop app, including one supplied at launch, also offers any newer copies of that project
whose writers have released them. Runs started with `--control` skip session markers and recovery prompts.

Copies saved after a graphics driver reset also get an origin record. If the launcher reopens
one of these copies, the recovery dialog only offers the remaining copies. If the record fails,
the app still tries to save and reopen the project and warns that recovery may be unavailable.

An autosave takes another name while the earlier copy belongs to another run whose marker remains,
or while that copy may still hold edits its saved project lacks. **Not now** leaves the copy available
for later recovery. While an app writes a saved project's copy it holds a lock on the copy's `.claim`
file (named like the record), so a second app with the same project open takes another name too.
A run reuses its chosen name for subsequent autosaves of that project, including when its preferred
names were occupied.

For copies from before origin records, the app reuses a saved project's original autosave name
only if the record is absent and the project file is strictly newer than the copy. A tie, a
missing project, a damaged record or an unrecognized name leaves the copy untouched.

## Camera views and projection

`camera.view {view}` looks at the mesh from one side (`front` from +Z, `back`, `left` from -X,
`right`, `top` and `bottom` at the orbit's ±89° pitch limit) and frames it; the projection stays.
`camera.view.front` … `camera.view.bottom` do the same without params (no default
shortcut, bindable in Settings ▸ Shortcuts). `camera.perspective` (F5) and `camera.orthographic` (F6)
change only the projection; position and rotation stay. None of them is an undo step. In the 3D
view, Alt+Shift+left drag orbits in 90° steps.

`camera.rotation {mode: constrained|free}` (or `camera.rotation.constrained` / `camera.rotation.free`,
the rotation dropdown of the top bar) picks the orbit: constrained (the default) keeps
the horizon level and stops at the poles; free is a trackball that turns the camera about its own axes,
so the model can be turned over and rolled. `camera.get` shows it as `rotation`; `camera.set` takes
`rotation` too. Switching keeps the direction of view; going back to constrained drops the roll.
Views saved in free mode restore their roll while free rotation is active. Older cameras and cameras
saved in constrained mode restore from yaw and pitch. Fixed views and `camera.set` yaw/pitch put a
free camera level. `camera.snapRotate {yaw?, pitch?}`
(whole 90° steps; the angles first go to the nearest step) is the command behind the Alt+Shift+left drag
("Camera snap rotate"); `camera.snapRotate.left|right|up|down` are its menu forms. `camera.next` and
`camera.previous` go to the next or previous saved camera (wrapping; from a view that is no saved
camera, the first or the last). The commands have no default keys and are bindable in Settings ▸ Shortcuts.
None is an undo step.

`display.set` also takes `alignment` (`world` or `camera`: the environment, and the key light with it,
turns with the camera about the vertical axis), `shadowMode` (`intensive`, `average` or `lightweight`, the
default: the shadow map's resolution) and `shadowOpacity` (0 to 1, default 1: how dark the shadows are).
Set `iorSpecular` to true to derive the Metallic Roughness surface reflectance at normal incidence
from `ior` (clamped to 1–3). Specular Level scales this reflectance in the viewport, both path
tracers and F0 map export. Path-traced transmission uses its own Fresnel calculation for glass
interfaces. The setting defaults to false and is saved with the project and its templates.

`viewport.view {mode: "image", image: <image resource>}` shows a project image as it is, stretched over
the UV square, on the mesh and in the 2D view (the view picker's "Other..."). `display.set {soloUnlit}`
(default true) says whether a single-channel view is flat; off, Base color, Metallic, Roughness, Normal
and Height are shaded on a lit neutral material in the 3D view. `viewport.nextChannel` and
`viewport.previousChannel` (C, Shift+C) visit the set's channels, then "Normal+height+mesh", and wrap.

`viewport.view {mode: "normalHeightMesh"}` is the combined "Normal+height+mesh" view: the surface normal
the shading uses (mesh normal, Height channel slope and Normal channel), unlit; the 2D view shows its
tangent-space form.

## Colour swatches

The project's swatches (`Project.swatches`, linear RGB, stored in the `.tcraft` file; projects without any
save none) are the Swatches row under the colour picker. `swatch.list` lists them, `swatch.add {color}`
(`[r, g, b]` linear or `"#rrggbb"`, clamped to 0..1) adds one at the end and
`swatch.remove {index}` removes one; `project.inspect` shows them as `swatches`. Applying a swatch is an
ordinary colour edit (`layer.fill.set {color}`).

## A fill's whole material

A fill layer or content fill effect can hold one built-in plain material whole (the Material side of
its Material section). `layer.fill.material {layer? | effect?, material}` sets every channel the
material writes from it, turns those channels on and the others off, and keeps the fill's projection;
`material: null` returns the channels to their defaults (a content fill effect keeps the channels it
changes, at their defaults); setting what the fill already holds adds no undo step. Smart materials (folders of layers) are added
with `material.apply` instead. The command rejects linked MaterialCraft fills. The fill remembers the material (`Fill.material`, saved only when set;
`project.inspect` shows it as `material`) until a channel's source is set on its own with
`layer.fill.set`. A plain material added from the shelf names its fill the same way.

## Folders, effect blending and masks

- `folder.contents.set {layer?, scale?, rotation?}` lays a Scale (multiplying every fill's tiling inside)
  and a Rotation (degrees added to every fill's angle) on a folder's contents, never written into the fills;
  `folder.contents.reset {layer?}` drops them and puts back the seeds `folder.randomizeSeeds {layer?}` changed.
  `folder.randomizeSeeds` gives every pattern, generator and noise filter inside a new seed (seeds that were
  equal stay equal) and returns `{seeds}`, how many changed.
- `effect.blending.modeToEveryChannel`, `opacityToEveryChannel` and `bothToEveryChannel {effect?, channel?}`
  give every channel of a content effect one channel's blend mode, opacity or both; `effect.blending.copy`
  and `effect.blending.paste {effect?}` carry every channel's blending between effects (a mask effect takes
  the shared one). `effect.set {effect, channel, blend?, opacity?}` sets one channel's blending and
  `effect.set {effect, channels: {roughness: false}}` switches a content effect's channels on or off.
- `mask.add.bitmap {layer?, image | alpha, projection?}` adds a mask fill reading an image's gray;
  `effect.set {effect, idMap: image resource | null}` gives a colour selection its own ID map in place of
  the baked one; `tool.material {maskImage: image resource | null}` paints an image's gray into masks.
- `effect.add.colorSelection {layer?, color?, tolerance?}` and `mask.add.heightCombination {layer?}` add a
  colour selection or a compare mask (this layer's height against the layers below) to a layer's mask,
  making the mask first when it has none; both return `{effect}`.
- `mask.copy {layer?}` copies the mask a layer draws with, painted pixels included, and
  `mask.paste {layer?}` replaces the layer's own mask with it in one undo step (an instance
  gets a mask of its own), in any texture set; the pixels are resampled to that set's size.
- `effect.filter.restoreDefaults {effect?}` puts a filter's parameters back to its defaults (name,
  channels and blending stay) and returns `{changed}`.
- `layer.fill.resetProjection {layer? | effect?}` puts the Fill section back to a new fill's (same
  projection kind; a placed frame, the symmetry and the sources stay). `layer.fill.resetFrame
  {layer? | effect?, keepCorners?: bool}` puts a warp's frame back around the mesh. By default it
  resets the corners. With `keepCorners: true` it preserves the corners and also resets projector
  rotation and scale. Projection Depth, crop and culling stay. Each reset is one undo step, or none
  when nothing changes.

## MaterialCraft materials

A v3 `.mcmat` holds a published SBS graph and its source assets. TextureCraft uses the shared `craft-mcmat` reader and cooks the archive through `materialcraft-cli`. The resulting fill stores its channel textures and the original archive in the project. Linked cooks use the Settings percentage of available RAM. A cook that exceeds the estimated budget reports the required and configured byte counts without replacing the current fill. Its exposed values, presets and mesh-map inputs appear in `project.inspect`. Republish older MCMAT files from their original authoring project. Procedural imports and re-cooks require the desktop CLI. Saved projects retain their baked maps for use in the browser.

Saving and linked cooks share one reservation for the configured RAM allowance. Autosave waits
until a cook releases the reservation. An explicit save or cook that conflicts with the other
operation returns a busy error and can be retried.

| Command | Params |
|---|---|
| `material.load` | `{path, above?, inside?, index?}`: `.tcmat`, `.mcmat` or `.mcraft` (cooked first) |
| `material.link.set` | `{layer?, id, value, cook?: true}`: a number, `[..]`, a bool, `"#rrggbb"` or a typed `{"t", "v"}`; re-cooks unless `cook: false` |
| `material.link.preset` | `{layer?, name, cook?: true}` |
| `material.link.map` | `{layer?, channel, output}`: the channel reads another output of the material |
| `material.link.resolution` | `{layer?, relative: -3..3 \| fixed: 128..8192, cook?: true}`: the size the material cooks at |
| `material.link.cook` | `{layer?}`: re-cook at its picked resolution (default: the texture set's) with its baked mesh maps (after a bake or a resize) |
| `material.link.saveSource` | `{layer?, path}`: the original linked source with its `.mcmat`, `.mcraft` or `.sbs` extension |

For a 1024-pixel texture set, TextureCraft requests `materialcraft-cli export source.mcmat maps --profile maps --size 1024x1024` with repeated `--set` and `--input` arguments. It discovers the published image inputs through `info` when the texture set supplies mesh maps. The desktop worker decodes the returned maps before installing the fill at its original drop target. The executable is resolved from
`$MATERIALCRAFT_CLI`, else `materialcraft-cli` next to the TextureCraft executable, else in a `MaterialCraft` folder beside TextureCraft's own folder (the launcher's layout), else on `PATH`
(the app is `$MATERIALCRAFT` / `materialcraft`). Baked maps feed graph input nodes whose identifier
matches the map's shared id (`ambientOcclusion`, `curvature`, `thickness`, `position`,
`worldNormal`, `normal`, `height`, `id`, `bentNormal`, `opacity`, `colorMap`, `worldDirection`;
case and underscores ignored; `normal` and `bentNormal` are tangent space, OpenGL green). Usages
map to channels of the same id (`baseColor`, `normal` in OpenGL convention, `roughness`, `metallic`,
`height`, `ambientOcclusion`, `emissive`, `opacity`, `specular`); missing channels join the texture
set.

## CLI

```sh
texturecraft-cli --version                                   # texturecraft-cli 0.1.0 (abc1234 2026-10-14)
texturecraft-cli info model.glb                              # triangles, materials, UV report
texturecraft-cli info project.tcraft                         # texture sets, layers, baked maps
texturecraft-cli commands --filter mask --json
texturecraft-cli new builtin:material_ball ball.tcraft --resolution 1024 --sample   # mesh maps baked at ≤ 1024 px
texturecraft-cli new model.glb model.tcraft --resolution 2048
texturecraft-cli run ball.tcraft layer.add.fill '{"color":"#c08040","metallic":1}' -o ball.tcraft --in-place
texturecraft-cli batch script.json
texturecraft-cli bake model.tcraft --resolution 2048 --maps ambientOcclusion,curvature,thickness --in-place
texturecraft-cli export model.tcraft out/ --preset "Unreal Engine (Packed)" --format png --size 2048
texturecraft-cli render ball.tcraft ball.png --size 1280x800 --view 3d --yaw 30 --pitch 15
texturecraft-cli render scene.tcraft hero.png --size 1200x900 --camera Hero --samples 2048   # a saved camera (camera.add), path traced
```

`<input>` is a `.tcraft` project, a mesh file or `builtin:<id>`. A batch script is a list of
steps or an object with an optional input and output (paths relative to the current directory):

```json
{
  "open": "builtin:sphere",
  "steps": [
    {"id": "layer.add.fill", "params": {"color": [0.6, 0.6, 0.62], "metallic": 1, "roughness": 0.3}},
    {"id": "bake.run", "params": {"resolution": 512}},
    {"id": "material.apply", "params": {"material": "iron_rusted"}}
  ],
  "save": "rusty.tcraft"
}
```

Every subcommand, `mcp` and `serve` work with the desktop app's saved settings (`ui.json` in the
app's settings folder, or `TEXTURECRAFT_DATA_DIR`): the project open limit, worker threads, the
cores and RAM share kept for file work, GPU raytracing for bakes, undo history steps, the cache
budget, the background color of renders and the local cache directory. A local run also loads the
brushes, project templates and export templates of the data folder (`mcp` and `serve` with roots
keep to their roots). `--no-prefs` starts from the defaults instead; `--data-folder`, `--threads`,
`--reserved-cores`, `--ram-percent`, `--open-limit-gib`, `--cache-budget-mib` (MiB or `auto`), `--undo-steps` and
`--gpu-raytracing true|false` override single settings.

The CLI is a console program and never opens a window; `render` needs a GPU or software adapter, unless it path
traces (`--samples`). Like the desktop app, it takes the high-performance GPU; `WGPU_ADAPTER_NAME`
(part of the adapter's name or backend) or `WGPU_POWER_PREF` (`high`, `low` or `none`) picks another.
`WGPU_BACKEND` narrows the list first, so a name on a backend it leaves out matches nothing.

`texturecraft-cli` follows [RFC-0018](https://github.com/storytold/craft-contrib/blob/main/rfcs/0018-cli-conventions.md)
(command-line conventions); `texturecraft-cli --help` and `<subcommand> --help` are the reference for every flag.
Exit status: 0 success, 1 a command failed, 2 a usage error (an unknown or repeated flag, a bad value, flags that
conflict or that the subcommand doesn't use, all checked before any file is touched), and 128 plus the signal number
when a signal ends the process. Errors are `error: <message>` on stderr. `--version`/`-V` work on every subcommand
(`texturecraft-cli 0.6.1 (<commit> <date>)`, with no `version` subcommand), and no arguments print the help on
stderr and exit 2. `info`, `run`, `batch` and `bake` print JSON because agents read it; `commands --json` prints the
list as JSON where it prints a table without it.

- **Mesh inspection.** `info model.glb` and `info model.gltf` run the full mesh importer before printing
  JSON. The report includes import warnings and working UV diagnostics. The importer also retains
  additional UV sets even though the JSON omits their coordinates. If those sets exceed the
  "Max RAM for file work" budget, the CLI prints no JSON, writes the read error to stderr and
  exits with status 1.
- **Project inspection.** `info project.tcraft` reports the saved project and checks the original embedded
  mesh for the `uv` report. Built-in meshes have no embedded file and return `uv: null`. If the project
  opens but the UV report fails, the CLI still prints the inspection with `uv: null`, writes the error
  to stderr and exits with status 1.
- **Environment.** `TEXTURECRAFT_CONTROL_TOKEN` is the one variable the CLI reads for a flag (`mcp --bridge`'s
  `--token`; `serve --port` reads it for its own token). The flag wins, an empty or blank variable counts as unset,
  and `--help` never shows its value. No variable grants file access (roots come from `--read-root`/`--write-root`)
  or replaces a file. The app's own `TEXTURECRAFT_NO_PREFS` is a setting of the app, not a flag fallback.
- **Replacing files.** `run -o` and `bake -o` onto the project they opened, and `bake` of a project without `-o`,
  need `--in-place`; `render` and `new` never replace their input, and `bake` of a mesh needs `-o`.
- **Packages.** The Linux packages (deb, rpm, tar.gz) and the FreeBSD package install `texturecraft-cli`'s man pages
  and its bash, zsh and fish completions. Nightly packages ship no CLI, so none; macOS and Windows are outside
  RFC-0018's scope.
- **Not yet.** The ast-grep scan of RFC-0018 section 3 is not switched on.
