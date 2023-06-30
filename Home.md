Welcome to the (_in-progress_) mpos-precept wiki!

## `mpos`
Add DOM elements to the scene based upon tag, tree, and settings.

### `.add`
Methods to grade and transform sets of elements or properties.
* `box` (rect, opts) -- transfers element properties and type into THREE
* `css` (el, traverse, unset) -- toggle ancestors `.unset` class (rotate, scale) and transform quirks of `box` matrix
* `dom` (selector, layers, update) -- parse HTML tags to depth
    |flat-grade|deep-grade|output types|add|
    |--|--|--|--|
    |`NodeIterator::data-idx`|`struct::mat`|`atlas::box`|`transforms::InstancedMesh`|
* `loader` (file, dummy) -- wrapper for THREE.FileLoader and THREE.SVGLoader
* `old` (selector) -- disposes of THREE group
* `shader` (canvas, texStep) -- texture atlas shader for Instanced Mesh
* `src` (el, url, attr) -- sets src

### `.gen` (num, selector)
Create dummy HTML layout for tests.

### `.init` ()
Initialize THREE scene and events.

### `.precept`
Criteria to filter DOM nodes.
* `allow` -- `['.allow', …]` DOM selectors for depth and hierarchy
* `block` -- `['.block', …]` DOM selectors to blacklist unsafe elements
* `canvas` -- atlas uses this globally
* `inPolar` (node, control) -- returns node visibility, to compare with threshold `.var.opt.inPolar`
  |false|true|1|2|3|4|
  |--|--|--|--|--|--|
  |empty, control !CONTAINS|control CONTAINS|not empty|tag|visible|in viewport|
* `index` -- count runs of `mpos.dom`
* `native` -- `['.native', …]` DOM selectors for CSS3D interactive
* `native3d` -- `[…]` DOM selectors stub for other 3D scenes
* `poster` -- `['.poster', …]` DOM selectors to draw texture atlas

### `.ux`
User-experience utilities.
* `event` (e) -- handle CSS3D pointerdown and form input
* `observer` -- IntersectionObserver will `update` elements which exceed `inPolar` threshold
* `raycast` (e) -- find DOM element in THREE scene, and highlight atlas
* `reflow` (e) -- lazily enqueue events to `update`, such as resize or scroll
* `render` -- tick a step


### `.var` 
Variables commonly referenced.
* `camera` -- THREE.PerspectiveCamera
* `carot` -- location of raycast element on `atlas` and visibility in regard to `inPolar`
* `controls` -- THREE.MapControls
* `cv` -- `true` once OpenCV was injected by class `.mp-loader` 
* `fov` -- `{ w, h, z, max }` viewport, offset, and baseline relative unit
* `geo` -- THREE.BoxGeometry
* `group` -- output from DOM selector
* `mat` -- THREE.Material for sides, cloned for front
* `mat_line` -- THREE.Material for back
* `mat_shader` -- THREE.RAWShaderMaterial for texture atlas
* `opt` -- `{ address, arc, depth, dispose, inPolar, selector, update() }` options for `dat.GUI`
* `pointer` -- mouse position
* `raycaster` -- THREE.Raycaster
* `reflow` -- setTimeOut
* `renderer` -- DOM elements
* `rendererCSS` -- DOM elements interactive
* `scene` -- THREE.Scene

## reference
### precept selector
Structure depth is determined by a hierarchy of semantics, children, and settings.
* `allow` whitelist -- `.allow,div,main,section,article,nav,header,footer,aside,tbody,tr,th,td,li,ul,ol,menu,figure,address`
* `block` blacklist -- `.block,canvas[data-engine~='three.js'],head,style,script,link,meta,applet,param,map,br,wbr,template`
* `native` CSS3DRenderer -- `.mp-native,a,iframe,frame,object,embed,svg,table,details,form,label,button,input,select,textarea,output,dialog,video,audio[controls]`
* `poster` html-to-image -- `.poster,canvas,picture,img,h1,h2,h3,h4,h5,h6,p,ul,ol,li,th,td,summary,caption,dt,dd,code,root`
* `native3d` environment -- `model-viewer,a-scene,babylon,three-d-viewer,#stl_cont,#root,.sketchfab-embed-wrapper,StandardReality`

### rect mat types
Media treatment is determined by tag, manual class, and settings.
* `self` -- generic
* `child` -- generic
* `native` -- CSS3D
* `poster` -- toSVG
* `loader` -- SVGLoader

### grade
Accumulate process data.
* `atlas` -- count of `mat` type `poster`
* `canvas` -- global canvas
* `cells` -- sqrt of half `maxEls`
* `group` -- THREE.Group
* `inPolar` -- count of elements at or above threshold
* `index` -- which run
* `maxEls` -- length of selector children
* `maxRes` -- `cells * minRes` or `16_384`
* `minRes` -- pow ( `fov` / `fov.max` ) * 128
* `ray` -- array index from `rects` to filter Instanced Mesh `instanceId` 
* `rects` -- array of `{ atlas, el, css, inPolar, mat, x, y, z }`
* `sX` -- scrollX
* `sY` -- scrollY
* `txt` -- array of #text nodes that were wrapped