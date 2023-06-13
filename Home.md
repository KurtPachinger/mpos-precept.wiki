Welcome to the mpos-precept wiki!

## Overview
In-progress...

## `mpos`

### `.add`
Add DOM elements to the scene based upon tag, structure, and view settings.
* `box` (rect, opts) -- transfers element properties and type into THREE.
* `css` (el, traverse, unset) -- toggle `.unset` class during creation of `box` matrix, and related quirks
* `dom` (selector, layers, update) -- parse HTML tags to depth
* `loader` (file, dummy) -- wrapper for THREE.FileLoader and THREE.SVGLoader
* `old` (selector) -- disposes of THREE group
* `shader` (canvas, texStep) -- texture atlas shader for Instanced Mesh
* `src` (el, url, attr) -- sets src

### `.gen` (num, selector)
Create dummy HTML test layout.

### `.init` ()
Initialize THREE.

### `.precept`
Criteria to filter DOM nodes.
* `allow` -- `['.allow', ...]` DOM selectors for depth and hierarchy
* `block` -- `['.block', ...]` DOM selectors to blacklist unsafe elements
* `canvas` -- atlas uses this globally
* `inPolar` (node, control) -- returns node visibility, which is compared to `.var.opt.inPolar`.
  |false|true|1|2|3|4|
  |--|--|--|--|--|--|
  |empty,control !CONTAINS|control CONTAINS|not empty|tag|visible|in viewport|
* `index` -- count runs of `mpos.dom`
* `native` -- `['.native', ...]` DOM selectors for CSS3D interactive
* `native3d` -- `[...]` DOM selectors stub for other 3D scenes
* `poster` -- `['.poster', ...]` DOM selectors to render texture atlas

### `.ux`
User-experience utilities.
* `event` -- handles CSS3D pointerdown and input
* `observer` -- IntersectionObserver for elements outside of `inPolar` threshold
* `raycast` -- finds DOM element from THREE scene, and highlights atlas
* `render` -- renders one step
* `resize` -- throttle resize

### `.var` 
Variables commonly referenced.
* `camera` -- THREE.PerspectiveCamera
* `carot` -- Indicates location of raycast element on atlas. Color represents visibility in regard to inPolar.
* `controls` -- THREE.MapControls
* `fov` -- `{ w, h, z, max }` field of view scale, offset, and baseline relative unit
* `geo` -- THREE.BoxGeometry
* `group` -- output from DOM selector.
* `mat` -- THREE.Material for sides, cloned for front.
* `mat_line` -- THREE.Material for back.
* `opt` -- `{ address, arc, depth, dispose, inPolar, selector, update() }` options for `dat.GUI`
* `pointer` -- mouse position
* `raycaster` -- THREE.Raycaster
* `renderer` -- DOM elements
* `rendererCSS` -- DOM elements interactive
* `resize` -- throttle SetTimeout
* `scene` -- THREE.Scene