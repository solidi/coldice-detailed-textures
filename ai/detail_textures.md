---
name: detail-textures
description: >-
  Author, update, or audit a Cold Ice Remastered map's detail-texture file
  (detailed-textures/maps/<map>_detail.txt) — new core/add-on maps, maps after a
  Cold Ice reskin, and project-wide TGA integrity sweeps.
---

# Detail Textures — Skill and Context

This file is both a **skill** (the step-by-step procedure below, to follow when
doing the work) and the **context** behind it (format, conventions, tools, gotchas
and history, from "Reference" on). Follow the procedure; consult the reference
sections it points to when a step needs a decision. Inside `hl-mods` the same
procedure is the `detail-textures` skill (`.github/skills/detail-textures/SKILL.md`);
update both when it changes.

## When to use this skill

- A new map (core or add-on) needs `maps/<map>_detail.txt`.
- A map was reskinned (`workspace/ai/map_retexture.md` checklist step 10) and its
  detail file must follow the new texture set.
- A detail file references missing TGAs, has gaps, or a project-wide audit is due.

Not for: creating or editing the TGA images themselves, or changing map textures.

## Inputs and output

| | Path (relative to `workspace/`) |
| --- | --- |
| Map source (core) | `maps/<m>/<m>.map` |
| Map source (add-on) | `add-ons/<m>/maps/<m>/<m>.map` |
| Map WAD (add-on) | `add-ons/<m>/wads/<m>/*.bmp` (one BMP per WAD texture) |
| Detail images | `detailed-textures/gfx/detail/*.tga` |
| Existing precedent | `detailed-textures/maps/*_detail.txt` |
| **Output** | `detailed-textures/maps/<m>_detail.txt` |

`detailed-textures` is a **git submodule**: commit the output there, then bump the
submodule pointer in `hl-mods`.

## Procedure

1. **Inventory the textures.** List every brush-face texture in the `.map` (4th token
   after the three `( x y z )` triples) plus every WAD-only animation frame
   (`+a…`, `+1…+9`) and tiling variant (`-1…-9`) — see "Textures the `.map` does not
   list". For add-ons the WAD BMP folder is the complete set; confirm the `.map` uses
   nothing outside it (Cold Ice `cir_*` textures mean it was reskinned — use
   "After a Cold Ice reskin"; a map with no detail file yet that is already
   reskinned takes its families' frames/tiles from the base WADs too, since swapped-in
   textures such as `+0~light5a` are not in the add-on BMP folder). Drop only tool textures (`null`, `clip`, `origin`,
   `aaatrigger`, `hint`, `skip`, `bevel`); keep `sky`.
2. **Gather evidence per texture.** Grep `maps/*_detail.txt` for existing mappings
   and `gfx/detail/` for an exact-name TGA (watch for case, `+0`/`+a`, `-0` prefixes).
3. **Decide per texture**, in this order (see "Mapping authoring patterns"):
   1. exact-name TGA;
   2. a verified **same-layout** sibling (tiling variant → `-0`/base, animation
      frame → `+0`, colour-only variant incl. halflife.wad's stock colour twins,
      re-tinted `cir_*` twin or add-on palette recolour);
   3. a tileable material from the vetted table.
   Precedent frequency is habit, not proof — a family-name match is not a layout
   match. When unsure, preview the images ("Previewing textures"); if you can't,
   choose the material and list the texture as unverified for the maintainer.
4. **Write the file** in the format under "`_detail.txt` format", grouped as
   `// Exact-name detail textures`, `// Same-layout siblings`,
   `// Lights and liquids`, `// Generic materials`, with a header naming the
   sources and the standard footer. Use the TGA's on-disk casing in targets.
   Copy the layout of `maps/frost_party_detail.txt` or `maps/cryotamination_detail.txt`.
5. **Validate** with the script under "Validating a detail file": every target TGA
   exists with exact case, no duplicate keys, every WAD texture covered, and
   `scan-gaps.ps1` reports `Total gaps: 0`. After a reskin the add-on WAD still holds
   the swapped-out originals, so "covered" means the map's faces plus the frame/tile
   families they use; the snippet's `UNCOVERED` lines for retired textures are
   expected. Don't run `apply-gaps.ps1` on a
   hand-authored file.
6. **Report** to the maintainer: entry count, departures from project precedent,
   and the textures whose layout match was not visually verified.

Done when step 5 passes and the file is committed in the submodule.

---

# Reference

## What detail textures are

Half-Life's `r_detailtextures 1` console variable enables a second high-resolution
overlay applied multiplicatively on top of base map textures at close range. This
gives surfaces the appearance of much higher detail without changing BSP geometry
or replacing the original WAD textures (which would alter lightmap baking and break
demo/server compatibility).

Each map ships with a `<mapname>_detail.txt` file that maps base WAD texture names
to overlay TGA files in `gfx/detail/`, plus a horizontal and vertical scale.

## File locations

- `maps/<mapname>_detail.txt` — per-map mapping files. Loaded by the engine when the
  map is started with detail textures enabled.
- `gfx/detail/*.tga` — the actual detail overlay images. Filenames here are referenced
  (without extension) from the mapping files. Lookups are case-sensitive on some
  filesystems (Linux servers/clients), so write the target in the exact on-disk casing
  (`detail/BLACK`, `detail/SKY`, `detail/METAL_BORD05`). Older files often don't.
- Map sources are **not** under `detailed-textures/`. Paths are relative to `workspace/`:
  - core maps: `maps/<mapname>/<mapname>.map`
  - add-on maps: `add-ons/<mapname>/maps/<mapname>/<mapname>.map`, with the map's own
    WAD sources as BMPs in `add-ons/<mapname>/wads/<mapname>/*.bmp`.
  Texture names appear as the 4th token after the three `( x y z )` plane-point triples
  on each brush face line.

## `_detail.txt` format

```
// optional comments

// [texture name]   [detail texture name]    [hscale]   [vscale]
c1a0_w4             detail/C1A0_W4           1.0        1.0
+0~light5a          detail/crystallized1     1.0        1.0
{icicle1            detail/dt_metal1         1.0        1.0
```

Rules and conventions observed across existing files:

- One mapping per line. Whitespace-separated; tabs are typical, but any whitespace works.
- `[texture name]` is the WAD texture name as it appears on a brush face. Case is
  insensitive when the engine looks up textures, but lower-case is the established
  convention in these files.
- Special texture-name prefixes are preserved verbatim:
  - `{`  transparent textures (e.g. `{icicle1`, `{ladder1`)
  - `!`  liquids (e.g. `!cir_water01`, `!waterblue`)
  - `+0…+9`, `+a…+j`  animated frame chains (each frame mapped individually; usually
    same detail target)
  - `-0…-3`  tiling/large-texture variants (each variant typically maps to the same
    `-0…` detail target)
  - `~`  self-illuminated/light variants
- `[detail texture name]` is always prefixed with `detail/` and refers to a TGA in
  `gfx/detail/` *without* the `.tga` extension. The actual TGA must exist on disk or
  the entry is silently dropped at runtime.
- `[hscale]` / `[vscale]` are float multipliers controlling detail tiling density.
  `1.0  1.0` is the overwhelmingly used default. Smaller values stretch the detail
  pattern (less repetition); larger values tile it more densely.
- Skip non-rendering tool textures: `null`, `origin`, `aaatrigger`, `contentwater`,
  `clip`, `hint`, `skip`, `bevel`, `sky` (visually `sky` is sometimes mapped, but it
  has no real effect).
- File traditionally ends with `// End detail texture file.` and a snarky comment
  block. Auto-tooling preserves that footer.

## Mapping authoring patterns

When picking a `detail/<X>` for a base texture, the project's existing files form
strong precedent. Common patterns:

- A detail TGA exactly named after the base texture is preferred when present
  (e.g. `c1a0_w4` → `detail/C1A0_W4`, `tnnl_w7b` → `detail/tnnl_w7b`).
- Light/glow textures (`+0~light*`, `~light*`, `light_*`) → `detail/crystallized1` or
  `detail/light3b`. `crystallized1` is preferred for animated `+0~`/`+a~` lights.
- Snow/ice surfaces (`cir_snow*`, `ci_flake*`, `{cir_tree*`) → `detail/snow2`.
- Brick variants → `detail/brickwall034a`, `detail/wall`, `detail/stone`.
- Rock/stone (`cir_rock*`, `cir_rocks*`, `cir_stone*`) → `detail/cir_rocks08`,
  `detail/stone3`, `detail/rockout`.
- `detail/cir_rocks03` does not exist in `gfx/detail/`; any legacy references
  should be normalized to `detail/cir_rocks08`.
- Wood (`cir_wood*`) → `detail/cir_wood07a`, `detail/cir_wood12a`.
- Metal panels, doors, signs, generic dark surfaces → `detail/dt_metal1`. This is the
  catch-all fallback — useful but high-noise when applied automatically.
- Water/liquids (`!water*`, `!cir_water01`, `scrollwater*`) → `detail/!WATERBLUE`.
- Sky → `detail/SKY` (or omit).

### Named detail TGAs are layout-specific — check before reusing

Most `gfx/detail/<name>.tga` files named after a base texture are a hi-res grayscale
relief of **that exact image**: vents, seams, rivets and panel edges are baked in at
fixed positions (e.g. `c3a2b_reac2c` has a louvred vent top-centre, `c1a0_labw4` a grille
strip along the top, `fifties_case` a specific panel/vent arrangement). Putting one on
a sibling texture with a different layout ghosts those features in the wrong place.

- Reuse a named detail on another texture only when the two share layout: tiling
  variants (`-1…-9` → its `-0`/base detail), animation frames (`+a…+j`, `+1…+9` →
  the `+0` detail), colour-only variants (`c2a3_gar4` → `c2a3_gar3`), or a detail that
  is plain enough to have no features to misplace (`c1a4_silo2b`, `tnnl_flr4`).
- Otherwise use a **tileable material** instead, even when a same-family name exists.
  A family-name match (`c3a2a_w1k` vs `c3a2a_w1`, `xcrate12b` vs `xcrate11b`) is not
  evidence of a shared layout.
- Precedent frequency measures habit, not fit. Many maps map `+0recharge` →
  `dt_metal1` (13×) although an exact `+0recharge.tga` HEV relief exists; some low-count
  sibling mappings (e.g. `crete2_flr03a` → `crete2_flr03ac`: mesh grid vs diamond plate)
  are visual mismatches. Prefer the exact TGA, then a verified same-layout sibling,
  then a material.

Vetted tileable materials (what each actually looks like):

| Detail | Look | Good for |
| --- | --- | --- |
| `dt_metal1` | scratched/veined grey metal | painted metal panels, doors, signs, crates, machinery |
| `METAL_BORD05` | vertical brushed-metal streaks | vertically grained metal (`generic029`, `generic031`) |
| `wall_generic`, `wall_generic2` | smooth plaster/concrete | painted walls (`c1a1w1*`, `c1a1_w1`), paths |
| `crete4_flr01`, `crete2_flr01` | plain concrete | seamless concrete floors |
| `stone3` | fine grain, 128px | subtle rough surfaces |
| `rockout`, `cir_rocks08` | organic / rocky noise | rock, dirt, Xen flesh (`c4a1a_swmpwl`, `c2a5mound*`) |
| `light3b` | two horizontal glowing bars | twin-bar lights (`~light3e`, `~light5f`) |
| `crystallized1` | hex cells | animated/other lights |
| `snowsphinc` | centred Xen orifice | `c4a1a_sphinc*` (same layout) |
| `!WATERBLUE` | blue caustics (coloured, 32bpp) | liquids; it tints, so expect a blue shift on non-blue fluids |

### Textures the `.map` does not list

The engine swaps in textures at runtime that never appear on a brush face:
animation frames (`+a…`, `+1…+9` alongside a `+0…` face) and random tiling variants
(`-1…-9` alongside a `-0…` face). Each needs its own line or those frames/tiles render
without detail. Enumerate them from the map's WAD (for add-ons, the BMPs in
`add-ons/<mapname>/wads/<mapname>/`; otherwise inspect the WAD named in the map's
`"wad"` key) rather than from the `.map`.

## Build / runtime pipeline

- `Build-Textures-Pack.ps1` and `Copy-To-Redist.ps1` (at the `detailed-textures/` root)
  bundle TGAs and every `maps/*_detail.txt` (core and add-on maps alike) into the
  redist drop the mod ships.
- The `powershell/` folder holds project-specific helpers used by those builders.
- The engine reads `<mapname>_detail.txt` on map load when `r_detailtextures 1`. The
  console var must be set before or at map start; mid-map changes do not always take.

## AI/automation tooling — `scripts/`

Standalone PowerShell utilities authored to bulk-analyze and bulk-edit the detail
mapping files.

**Always pass both paths explicitly.** The built-in defaults resolve relative to the
`detailed-textures/` folder and point at a non-existent
`detailed-textures\detailed-textures\maps`, so a bare run throws. Each run only scans
maps found under `-MapsDir`, so core and add-on maps need separate runs:

```powershell
cd c:\hl-mods\workspace\detailed-textures
.\scripts\scan-gaps.ps1 -DetailDir .\maps -MapsDir ..\maps                      # core maps
.\scripts\scan-gaps.ps1 -DetailDir .\maps -MapsDir ..\add-ons\frost_party\maps  # one add-on
```

- [scripts/scan-gaps.ps1](../scripts/scan-gaps.ps1)
  - For each `<mapname>_detail.txt`, parses `<MapsDir>/<mapname>/<mapname>.map`,
    extracts every brush-face texture, and reports textures used by the map but not
    yet defined in its detail file — *if and only if* that same texture has a known
    mapping in at least one other detail file in the project.
  - Blind spots: it only sees brush faces (no WAD-only `+a`/`-1` frames), skips `sky`,
    and only suggests textures some other map already maps. "0 gaps" means "nothing
    the project already knows is missing", not "complete".
  - Output columns: `Map`, `Texture`, `Detail` (most common existing mapping),
    `Frequency` (how many other maps use that exact mapping), `Variants` (how many
    distinct detail targets the texture is mapped to across the project; `1` =
    unanimous).
  - Ends with a per-map gap count summary. Read-only; makes no edits.

- [scripts/apply-gaps.ps1](../scripts/apply-gaps.ps1)
  - Same scan logic as `scan-gaps.ps1`, but writes the high-confidence subset back
    into each `<mapname>_detail.txt`. Current selection criteria:
    - `Variants == 1` (unanimous mapping across the project)
    - `Frequency >= 3` (used by 3+ other maps)
    - excludes the `detail/dt_metal1` generic filler
  - Inserted entries are placed under a `// Auto-filled high-confidence mappings`
    header just before the `// End detail texture file.` footer (footer preserved).
  - Tunable: edit the three guard conditions in the script to broaden/narrow the
    scope (e.g. lower `Frequency`, allow `dt_metal1`, allow `Variants <= 2`).
  - Repeat runs skip already-defined textures, but the `// Auto-filled` block may
    still be appended again, so prefer running scan first and reviewing changes
    before rerunning.

### Adding a new map

Follow "Procedure" at the top of this file. Worked examples:

- `frost_party_detail.txt` (add-on, 139 entries, every texture in `frost_party.map`
  plus its WAD's `+a`/`-1…-3` variants; updated after the map's Cold Ice reskin, see
  below).
- `cryotamination_detail.txt` (add-on, 160 entries after the Cold Ice reskin; first
  written for the original from every BMP in `add-ons/cryotamination/wads/cryotamination/`).
  Prefers exact TGAs over the
  habitual `dt_metal1` (`+0medkit`/`+amedkit`, `+0recharge`/`+arecharge`,
  `+a~generic86r`). Unverified layout picks: `c1a4tnnl1c` → `c1a4tnnl1`,
  `c1a4_silo4a` → `c1a4_silo2b`, `crete4_trd02/03` and `tnnl_flr7b` → `crete4_flr01`,
  `out_roof2` → `stone3`, `{grass1` → `rockout`. Reskin pass: 31 swapped-out
  entries (incl. whole `-Nsilo2_p2b`/`-Nout_rk5`/`-Nsilo2_wall2` families) retired,
  26 added; `{ladder2` → `{LADDER1` (same rail/rung layout, colour variant).
- `rimewaste_detail.txt` (add-on, 324 entries, written once for the already-reskinned
  map; review round 3 retired `crate09/b/c` for `cir_crate11` → `cir_crate16` and
  `cir_crate15`). Keys = the reskinned `.map` faces plus every `+N`/`+a`/`-N` member of the
  families it uses, looked up in the base WADs *and* the add-on WAD (a swapped-in
  `+0~light5a` or `-0silo2_p2` brings frames/tiles from halflife.wad). 74 exact TGAs,
  41 same-layout siblings, 15 lights/liquids, 195 materials (mostly `dt_metal1`).
  Unverified layout picks (precedent from frost_party/cryotamination, not compared
  side by side): `silo2_w2`/`silo2_w2c` → `silo2_w2b`, `out_wall3c`/`out_wall3d` →
  `out_wall3b`, `fifties_cmp3a` → `fifties_cmp3b`, `tnnl_flr4c` → `tnnl_flr4`,
  `-Nsilo2_cor2` → `silo2_cor2`, `-Nout_wall9` → `out_wall9`, `~light3f` → `light3b`.

### After a Cold Ice reskin (`workspace/ai/map_retexture.md`)

A reskin swaps textures in the `.map`, so the detail file must follow:

1. List the reskinned map's face textures. Drop entries whose texture, and every
   frame/tile variant of its family (`+0/+a…`, `-0…-9`), no longer appear. Keep `sky`.
2. **Re-tinted twins inherit the original's detail.** The glacialcore/datafloe/coldice
   `cir_*` twins are the same image re-coloured (same size, same layout), so a named
   detail of the Half-Life original fits them exactly: `cir_c1c` → `c1a4_c1c`,
   `cir_flr1` → `c1a1_flr1`, `cir_flr2c` → `c1a1_flr2a` (colour sibling of `c1a1_flr2c`),
   `cir_gen95c` → `generic95c`, `cir_generic015n` → `generic015n`, `cirte4_flr02` →
   `crete4_flr02`, `cir_silo2b` → `c1a4_silo2b`, `cir_pan1` → `-0c2a4_pan1`,
   `cir_crate33` → `xcrate9a`. The twin list is in `ai/map_retexture.md` §4.
   The same holds for halflife.wad's stock colour twins (`tnnl_w5e` → `tnnl_w5e3`,
   `c1a1_dr3` → `c1a1_dr3b`, `-Nsilo2_p2` → `silo2_p2`) and for palette-only
   recolours an add-on ships (`cir_c1a4i_w1s`/`cir_c1a4i_w1v` → `c1a4i_w1a`/`c1a4i_w1b`
   in rimewaste). When the original has no named TGA either (`c1a3_w2a` →
   `cir_c1a3_w2a`), use a material (`wall_generic` for painted concrete).
3. A texture placed with `fit=1` (rescaled to its own size) keeps its own layout, so map
   it by the *new* texture (e.g. `cir_pan1` swapped in for `trrm_pan4` uses the
   `c2a4_pan1` relief, not `trrm_pan4`'s).
4. New light textures need their WAD frames too (`+a~tnnl_lgt3`, `+a~generic86b` come
   from halflife.wad, not from the add-on WAD).
5. Coldice-only textures with no twin: exact TGA when it exists (`cir_rock11`,
   `cir_rock16`, `cir_snow02`, `snowsphinc`, `stripes4`), otherwise a material checked
   against the base image: diamond plate `cir_metal06` → `tnnl_flr12`, plank crate
   `cir_crate17` → `cir_wood07a` (the `crate10_stalkyard`/`crate02` reliefs have
   horizontal planks), snow/ice incl. `{icicle1` → `snow2`, painted/corrugated metal →
   `dt_metal1`.
6. Icicle strips bring `{icicle1` and `{invisible` (fully transparent; map it anyway so
   `scan-gaps.ps1` reports 0 gaps).
7. Verify as for a new map: TGAs exist with exact casing, no duplicate keys, map + WAD
   frames covered, `scan-gaps.ps1` → `Total gaps: 0`.

### Previewing textures

Viewing images beats guessing from names. Base textures for add-ons are plain BMPs;
`gfx/detail` TGAs are type 2 (raw) or type 10 (RLE), 24/32-bpp, which
`System.Drawing` cannot open and Python/PIL is not installed. Agent image viewers
read only PNG/JPEG/WebP/GIF, so neither format can be viewed directly — convert first
(BMP → PNG via `System.Drawing.Bitmap.Save`). A ~15-line C# TGA
decoder loaded via `Add-Type -ReferencedAssemblies System.Drawing.Common,System.Drawing.Primitives`
(header bytes 12–17 = width, height, bpp, descriptor; bit 5 of the descriptor = top-down;
RLE packets: high bit = run) is enough to render base/detail pairs side by side into a
PNG contact sheet for review.

### Validating a detail file

Partial check for one map. `Test-Path` is case-insensitive on Windows, so this
compares names with `-ccontains` to catch casing that would break on Linux. The
WAD coverage line checks only the add-on WAD inventory. Passing this snippet is
not sufficient to complete procedure step 5: separately compare the keys against
the `.map` face list and active animation/tiling families from every referenced
WAD, including shared WADs such as `halflife.wad`. For core maps, replace the
add-on inventory check with that map-and-WAD comparison.

```powershell
$m    = 'cryotamination'
$root = 'c:\hl-mods\workspace\detailed-textures'
$tgas = (Get-ChildItem "$root\gfx\detail" -Filter *.tga).BaseName
$keys = @()
Get-Content "$root\maps\${m}_detail.txt" | ForEach-Object {
    $t = $_.Trim(); if (-not $t -or $t.StartsWith('//')) { return }
    $p = $t -split '\s+'; $keys += $p[0]
    if ($tgas -cnotcontains ($p[1] -replace '^detail/','')) { "MISSING/CASE: $($p[0]) -> $($p[1])" }
}
"entries: $($keys.Count)"
$keys | Group-Object | Where-Object Count -gt 1 | ForEach-Object { "DUP: $($_.Name)" }
(Get-ChildItem "c:\hl-mods\workspace\add-ons\$m\wads\$m" -Filter *.bmp).BaseName.ToLower() |
    Where-Object { $_ -notin 'aaatrigger','clip','null','origin' -and $_ -notin $keys } |
    ForEach-Object { "UNCOVERED: $_" }
Push-Location $root
.\scripts\scan-gaps.ps1 -DetailDir .\maps -MapsDir ..\add-ons\$m\maps | Select-Object -Last 3
Pop-Location
```

Pass = only `entries: N` and `Total gaps: 0` printed.

### Validating that detail TGAs exist

Quick (case-insensitive) PowerShell check for a single file:

```powershell
$map = 'suspension'
$detail = "c:\hl-mods\workspace\detailed-textures\maps\${map}_detail.txt"
$gfx    = 'c:\hl-mods\workspace\detailed-textures\gfx\detail'
Get-Content $detail | ForEach-Object {
    $t = $_.Trim()
    if ($t -eq '' -or $t.StartsWith('//')) { return }
    $parts = $t -split '\s+'
    if ($parts.Count -lt 2) { return }
    $tga = Join-Path $gfx (($parts[1] -replace '^detail/','') + '.tga')
    if (-not (Test-Path -LiteralPath $tga)) { "MISSING: $($parts[0]) -> $($parts[1])" }
}
```

Full-project audit (all `*_detail.txt` files):

```powershell
$root = 'c:\hl-mods\workspace\detailed-textures'
$gfx  = Join-Path $root 'gfx\detail'
Get-ChildItem (Join-Path $root 'maps') -Filter '*_detail.txt' | ForEach-Object {
  $mapFile = $_.FullName
  Get-Content $mapFile | ForEach-Object {
    $t = $_.Trim()
    if ($t -eq '' -or $t.StartsWith('//')) { return }
    $parts = $t -split '\s+'
    if ($parts.Count -lt 2) { return }
    $name = $parts[1] -replace '^detail/',''
    $tga  = Join-Path $gfx ($name + '.tga')
    if (-not (Test-Path -LiteralPath $tga)) {
      "MISSING: $mapFile :: $($parts[0]) -> $($parts[1])"
    }
  }
}
```

### 2026-10-01 integrity sweep (applied)

One full pass was run over `maps/*_detail.txt` to verify every `detail/<name>` has
a matching `gfx/detail/<name>.tga`. The following broken references were found and
fixed:

- `+abutton4 -> detail/button4` (missing `button4.tga`) in:
  - `doublefrost_detail.txt`
  - `focus_detail.txt`
  - `ice_pit_detail.txt`
  - normalized to `detail/+0button4` (existing `+0button4.tga`, already used by
    `+0button4` and by `frostfire_detail.txt`).
- `generic106b -> detail/generic106b` (missing `generic106b.tga`) in:
  - `frozenwarehouse_detail.txt`
  - `training_detail.txt`
  - normalized to `detail/generic106a` (existing sibling detail texture).
- `crate11 -> detail/crate11_stalkyard` (missing `crate11_stalkyard.tga`) in:
  - `training_detail.txt`
  - normalized to `detail/crate10_stalkyard` (existing stalkyard crate family
    texture used in the same file).

Post-fix audit result: no unresolved detail mappings remain in
`workspace/detailed-textures/maps/*_detail.txt`.

## Known gotchas

- The `.map` parser in `scan-gaps.ps1` keys off lines starting with `( ` and counts
  three `)` characters before reading the texture token. Custom map exporters with
  non-standard whitespace may slip past it; spot-check unfamiliar maps.
- Texture names in `.map` files appear in the case the editor wrote (often UPPER);
  the detail-file convention is lower. The scanner lower-cases both sides for
  comparison, so casing differences won't cause false gaps.
- Legacy mappings may omit the required `detail/` prefix (for example
  `silo2_wet4d  silo2_wet4d`), which causes the engine lookup to fail even when the
  TGA exists (`gfx/detail/silo2_wet4d.tga`). Normalize these to
  `silo2_wet4d  detail/silo2_wet4d`.
- Some mappings are intentionally divergent between maps (e.g. `{icicle1` is `snow2`
  in some maps and `dt_metal1` in others) for stylistic reasons. The "Variants > 1"
  filter in `apply-gaps.ps1` skips these so author intent isn't overwritten.
- `r_detailtextures` is disabled by default in vanilla Half-Life builds; users have
  to enable it explicitly. Don't assume players see these overlays.
