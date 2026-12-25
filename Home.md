# mpos
For more abstract information, view the [Welcome](../#mpos-precept) or [Process Flow](Process-Flow).

```js
import * as MP from "./mpos.js";
```

## `MP.View`
Initialize WebGPU scene, containers, observers, and EventListeners. Accepts `{ scene, camera, renderer, controls, host }` to attach as a proxy.
- `View(opts)` — Async stage builder; creates standalone `WebGPURenderer` + `CSS3DRenderer` + `GUI`, or binds host scene graph in proxy mode.
- `View.dispose()` — Disconnects observers, clears timers, disposes renderers, and runs `Utils.end(Props.grade, "grade")`.

## `MP.Mod`
Imposter DOM rects in THREE.

### `Mod.view`
- `add` — [Traverse HTML nodes](Process-Flow#precept-grade) and build or append to `grade`. Removes old objects and creates atlas.
- `treeFlat` — Index elements (`data-idx`), wrap orphan `#text` nodes, and collect `#comment`/`TEMPLATE` scripts.
- `treeDeep` — Recursively traverse element children and grade by [`Precept`](#precept) match up to `opt.depth`.
- `treeSort` — Tail pass to prune ungraded rects, size atlas via `grade.mmFull(true)`, bind `InstancedMesh`/`uvOffset`, and run `Precept.parse`.

### `Mod.set`
Methods to grade and transform sets of elements or properties.
- `box` — [Create geometry from element type, and update matrix](Process-Flow#sync-box). Gates redundant work via `Bloom.gate()` and lazily calls `doLoad`.
- `cache` — Store loaded asset entries in `Props.cache` with `userData.cache = true`.
- `css` — Accumulate styles and transforms from synthetic bubble/capture phase (`WeakMap` cache). Resolves `rect.css.flags`, `rect.css.diff`, `Taxonomy.role("css")`, and `Bloom.classify()`.
- `fit` — Normalize child AABB around `(0,0,0)` and scale `doLoad` groups to fit `dummy` bounds.
- `inPolar` — Return node visibility (`0`–`4`), compare against `grade.inPolar` threshold, and toggle `Rect.ST_FOVEA`. Opacity `<= 0.25` is not visible.

  | `0` | `1` | `2` | `3` | `3.5` | `4` |
  | :---: | :---: | :---: | :---: | :---: | :---: |
  | culled / `opacity <= 0.25` | non-empty text | tag | visible box | bleed margin | in viewport |

- `key` — Map `rect.idx` to `rect.major` (`atlas` or `other`), assign initial mip tier from `grade.atlas.avg`, or flush `revoke`.
- `use` — Utility wrapper around `toMay` for manual matrix updates.

### `Mod.step`
- `sync` — [Queue of rects](Process-Flow#sync-frame) is updated within `TTime.tick()` quality budget.
- `rate` — Frame phase to [propagate or reduce](Process-Flow#sync-phase) `rect` state via `Bloom.shouldWake`, `Taxonomy.role("phase")`, `Mod.set.css`, and `push_bloom` child-to-parent infection.
- `atlas` — Draw cells of qualified `rect.bprop()` candidates using [html-to-image](https://github.com) (`Clone.lod`), `Precept.simhash` shared pools, and `TTime.sliceBudget()`.
- `transforms` — Compose `box` and update `uvOffset`/instance color (`opt.bloom` swatch or CSS `backgroundColor`). Rebuilds `UX.raycast.events` whitelists and calls `UX.render`.

## `MP.UX`
User-experience utilities.
- `event` — Handle pointer events (`pointerdown`, `pointermove`, `click`) using `UX.raycast` metadata and dispatch synthetic `PointerEvent`s to DOM.
- `observer` — `UX.oIntersect` (`IntersectionObserver`) and `UX.oResize` (`ResizeObserver`) enqueue elements crossing viewport/size boundaries.
- `raycast` — Instanced `atlas` layer (`events.atlas`) and `other` map (`events.other`) resolve `data-idx` (with cylindrical `opt.arc` correction) and update `#caret`.
- `reflow` — Coalesce `delay`, `scroll`, `resize`, and `intersect` triggers via `TTime.due` and `rAF`.
- `render` — Handle unfocused tab backoff (`TTime.slow`), run `onBeforeRender` hooks on `pingpong`, update world matrices, render WebGPU + CSS3D, and call `TTime.commit()`.
- `timers` — `{ reflow[], delay[], clear(key) }` Active timer handles (`delay: 0` runs at 60Hz floor; `-1` clears).

## `MP.TTime` & `MP.Bloom` & `MP.Taxonomy`
Cadence, speculative gating, and temporal pattern classifiers.
- `TTime` — Sealed clock (`delay`, `quality`, `now`, `st: { gate, subsub, pingpong, fuse: { flush } }`), `tick()`, `commit()`, `sliceBudget()`, and `due(key, spanMs, opts)` one-shot deadline scheduler.
- `Bloom` — Speculative pre-pass (`NONE`, `GREEN`, `RED`, `BROWN`; `F_WAVE`, `F_PUSH`, `F_CSS`; `SKIP_XFORM`) with `shouldWake()`, `infect()`, `classify()`, and `gate()`.
- `Taxonomy` — Predicate queries `is(rect, query, opts)` (`moved`, `scroll`, `box90`, `phase`, `visible`, `idle`, `canonical`, `cadence`, `locked`), `role(rect, domain)`, and 4-layer packed CC rings `band(rect, domain)` (`0x80` candidate → `0x40` sentinel).

## `MP.Props`, `MP.Assets`, & `MP.Utils`
Shared state, TSL shader resources, and utilities commonly referenced.
- `Props` — `{ batch, cache, fov, opt, optDefaults, grade, scene, renderer, rendererCSS, camera, controls, gui, caret, proxy }`.
  - `fov` — `{ basis, dpr, width, height, z }` Viewport dimensions, effective DPR, and base box depth.
  - `opt` — `{ request, selector, custom, depth, inPolar, arc, delay, bloom, pointer, update() }` GUI and template parameters.
- `Assets` — Frozen class holding `geo` (`BoxGeometry`), `warpLens` (TSL cylindrical curve deformer), `mat`, `mat_line`, `mat_shader` (atlas sampler + bloom tint), and `mat_shape`.
- `Utils` — Common utilities:
  - `arc` — `(x) => { z, rotY }` CPU cylindrical warp matching `Assets.warpLens`.
  - `chain` — `(element, opts)` Helper generating nested `<mp class="mp-allow">` hierarchy chains.
  - `diffs` — `{ rect, matrix, tween, flow, phase }` Test element attributes and styles for variation.
  - `dpr` — `(distance)` Compute effective pixel ratio from camera distance and update `Props.fov.dpr`.
  - `end` — `(grade, mode, target)` Dispose resources (`"dispose"`), revoke single/batch rects & reclaim atlas cells (`"revoke"`), or tear down full grade (`"grade"`).
  - `eq` — `(value, opts)` Epsilon rounding, shallow/number `{ diff }`, and online running mean `{ avg }`.
  - `load` — `(packet, opts)` Fetch XML templates (`io: "xml"`), load element sources (`io: "src"`), or poll async `rect` keys.
  - `march` — `(element, opts)` Get ancestor `root` depth and remaining `slot` depth.
  - `omni` — `(terms, opts)` Resolve `Rect`s and DOM nodes by `data-idx`, CSS selector, or keyword (`atlas`, `other`, `first`, `last`).
  - `pyr` — `(width, height, thumb)` Return dimensions scaled to `thumb` long edge.
  - `resort` — `(map)` Convert `grade.rects` Map values to an Array of live elements.

---

# Reference

## Precept
Match element `rect.major` (`atlas` / `other`) and `rect.minor` via selector hierarchy.
- `allow` — `.mp-allow, div, svg, main, article, section, header, footer, nav, aside, address, figure, details, table, thead, tbody, tfoot, hgroup, tr, menu, ul, ol, dl, li:has(ul, ol, dl), form, fieldset, dialog, output, search, noscript`
- `block` — `.mp-block, br, wbr, style, script, link, meta, template, map, source, track, colgroup, param, canvas[data-engine*="three.js"], iframe:not([data-idx] iframe:where([src^="https://"], [src^="/"], [srcdoc*="//_THREE_"]))`
- `poster` — `.mp-poster, img, picture, canvas, span, h1, h2, h3, h4, h5, h6, p, li, a, figcaption, summary, caption, legend, blockquote, th, td, dt, dd, label, button, input, select, textarea, progress, meter, pre, code, math, q, cite, time, mark`
- `native` — `.mp-native, app-root, canvas, iframe, frame, object, embed, video, audio[controls]`
- `native3d` — `model-viewer, a-scene, babylon, three-d-viewer, #stl_cont, .sketchfab-embed-wrapper, StandardReality`
- `cors` — `iframe, object, .yt`
- `unset` — `.mp-offscreen`
- `manual` — `.mp-loader, .mp-poster, .mp-native`
- `tween` — `align-content, animation, background, background-blend-mode, border, border-radius, box-shadow, color, display, filter, flex, float, font, margin, mask, mix-blend-mode, opacity, padding, position, transition, visibility, z-index`
- `simhash` — FNV-1a hash function + `simhash.key(rect, mip)` shared atlas pool deduplicator + `simhash.observe(grade)` `MutationObserver`.
- `parse` — `(node, grade)` Compiles `#comment` or `<template><script>` blocks prefixed with `//_THREE_`, injecting `(THREE, MP, foreign, signal)` and registering `{ opts, onAfterTree, onAfterLoad, onBeforeRender, unload }`.

Match element `rect.minor` to determine functional output:
- `self` — Container background/border (`!(state & ST_COMPOSITE)`).
- `child` — Leaf container (`!(state & ST_COMPOSITE)`).
- `poster` — Composite subtree raster baked into texture atlas (`ST_COMPOSITE`, tiered via `Clone.lod`: `Normal`, `Draft`, `Economy`).
- `native` — Interactive media/control (`ux.i = 1`, min mip `+0.50`) or `CSS3DObject` if `cors` / `native3d`.
- `loader` — Async external/procedural resource routed through `doLoad(rect, dummy)` (`mpos_load.js`):
  - `TXT` / inline text & emoji & `<svg>` — `SDFLoader` (`TinySDF` + shared `512x512` `DataTexture` glyph/emoji/SVG atlas).
  - `JPG|JPEG|PNG|WEBP` — `OPENCVLoader` (CIE Lab `kmeans` → Voronoi → 2x `findContours` → `THREE.ShapeGeometry`).
  - `WEBM|MP4|OGV` — `THREE.VideoTexture` on `Assets.mat_shape`.
  - `GIF` — `gifuct` pre-rendered frame canvases ticked on `TTime.st.pingpong`.
  - `GLB|GLTF` — `GLTFLoader` with `DRACOLoader`.
  - `SVG` — `SVGLoader` merged vertex-colored `ShapeGeometry` + strokes.
  - `JSON` — `THREE.ObjectLoader` (cached in `Props.cache`).

## Grade
Attributes of hierarchy traversal and atlas state.
- `atlas` — Texture atlas state (used for `major === "atlas"`):
  - `avg` — `{ average, count }` Online Welford mean of composite rect pixel areas.
  - `canvas` / `ctx` — `512x512` offscreen 2D canvas backing `CanvasTexture`.
  - `cells` — Total logical grid columns (`8` default; expands in `mmFull`).
  - `drain` — `{ queue, active }` Slice-throttled `toSvg` backlog bounded by `TTime.sliceBudget()`.
  - `gen` — Atlas generation counter; increments on `resetAtlas()` to discard stale async decodes.
  - `instanced` — `THREE.InstancedMesh` (`layer 2`, `RESERVE >= 8192`).
  - `renderer` — `htmlToImage.createRenderer(Clone)`.
  - `shared` — `Map<simhashKey, { uv, ready, refs, rects }>` Deduplicated atlas cell pools.
  - `size` — Texture dimension (`512`).
  - `swatch` — `{ alpha, new, old, x, y }` Unpainted placeholder swatch coordinates and `THREE.Color` scratch instances.
  - `uv` — `[tier]: { idx, span, area, free, map, xColumn }` Mip bucket allocation (`+0.00`, `+0.25`, `+0.50`, `+1.00`, `+2.00`), distributed by `Grade.makeUV()` and grown by `grade.mmFull(true)`.
  - `uvOffset` — `THREE.InstancedBufferAttribute` (`vec3(wX, 1 - wY, w)`).
- `batch` — Monotonic build increment (`++Props.batch`).
- `capture` — `{ hover, active, focus }` `Set`s of active pseudo-state elements.
- `depth` — Maximum recursion depth from root.
- `el` — Root `HTMLElement`.
- `elsMax` / `elsMin` — Indexed DOM element count vs. active keyed rect count.
- `group` / `foreign` / `abort` — Root `THREE.Group`, `//_THREE_` procedural `THREE.Group`, and `AbortController`.
- `inPolar` — Active visibility threshold (`Props.opt.inPolar`).
- `major` — `{ atlas, other, queue, revoke, text, scripts }` Partitioned index sets, wrapped text `WeakMap`, and script nodes.
- `rects` — `Map<string, Rect>` mapping `data-idx` to `Rect`.
- `wait` — `false | Infinity` sync lock while building.

## Rect
Attributes and State Trifecta of each graded element.
* `state` (`uint8` lifecycle) — `ST_KEYED`, `ST_CELL`, `ST_PAINTED`, `ST_DIRTY`, `ST_REVOKED`, `ST_REQUEUE`, `ST_COMPOSITE` (`poster|native`), `ST_FOVEA` (`inPolar + 0.5 >= grade.inPolar`).
* `css` — `{ flags, diff, matrix, rotation: { x, y, z }, scale, style, simhash }`
  - `flags` (`uint8` traits) — `CSS_STYLED`, `CSS_FLOW`, `CSS_TRANS`, `CSS_ANIM`, `CSS_XFORM_2D`, `CSS_XFORM_3D`, `CSS_ROTATE`, `CSS_SCALE`.
  - `diff` (`uint24` deltas) — **Raster (`0x0000FF`):** `DF_HTML`, `DF_TWEEN`, `DF_PHASE`, `DF_SIZE` | **Xform (`0x00FF00 | DF_SIZE`):** `DF_SCROLL`, `DF_TRANSLATE`, `DF_ROTATE`, `DF_SCALE` | **Tax (`0xFF0000`):** `DF_CANONICAL_MIX`, `DF_MATURE`, `DF_CYCLIC`, `DF_PURE_SCROLL`, `DF_BOX90`, `DF_CADENCE`.
* `bound` / `prevBound` — `DOMRect` + `{ box: { width, height } }` differenced in `css` and transformed in `box`.
* `diffs` — `{ bound, simhash }` Snapshot from last `DF_XFORM` commit and per-frame mutation flag.
* `bloom` — `{ mask, code, ttl }` Ephemeral speculative sweep state.
* `el` — Bound `HTMLElement`.
* `frame` / `paintFrame` — Last `grade.frame` processed by `set.css` and last painted frame (`step.atlas` round-robin).
* `idx` — Element identifier (`data-idx` / `userData.idx`).
* `inPolar` — Visibility score (`0`–`4`).
* `lod` — Active `Clone.lod` tier (`0`: Normal, `1`: Draft, `2`: Economy).
* `major` / `minor` — Coarse pipeline (`atlas` | `other`) and fine precept role (`self`, `child`, `poster`, `native`, `loader`, `wire`).
* `obj` — `THREE.Object3D` (`Group`, `CSS3DObject`, `LineSegments`, or `SDFLoader`) when `major === "other"`.
* `phase` — Interactive state machine (`0`: idle, `1`: enter, `2`: active, `3`: exit, `4`: tail fuse pending).
* `uv` — `{ mip, baseMip, w, x, y, wX, wY, sharedKey, lastHash }` Atlas cell coordinates and mip scale (`Rect.makeUV()`).
* `ux` — `{ i, o }` Input eligibility (`i`) and transient priority boost counter (`o`).
* `z` — Graded DOM hierarchy depth.
* `bprop(grade)` — Atlas eligibility and priority tier (`-1`: skip, `0`: phase/core unpainted, `1`: requeued core, `2`: core/bleed unpainted, `3`: bleed/structural).
