Welcome to the (_in-progress_) mpos-precept wiki!

## `mpos`
See the welcome or wiki for more information.

## `.fnVar` *( tool, value, opts )*
Utility for `tool` to map key in variable scope, and act as an access gateway or filter.

## `.init` *( opts )*
Initialize scene, containers, and EventListeners. You may provide a `scene`, `camera`, and `renderer`.

## `.mod`
   - ### `add` *( selector, opts )* ::
     Parse HTML tags to depth (including comments) and update `grade`.
       - a `#comment` node which begins `//__THREE__` will `exec()` or use `opts.parse()` if provided
       - an unwrapped `#text` node with siblings (inline) will be wrapped `.mp-poster` to be drawn

   - ### `precept` *{ }* ::
     Criteria to filter DOM nodes.
       - `allow` -- `['.mp-allow', …]` DOM selectors for depth and hierarchy
       - `block` -- `['.mp-block', …]` DOM selectors to blacklist unsafe elements
       - `cors` -- `['iframe','object','.yt']` DOM selectors for foreign objects, which don't draw in `html-to-image`
       - `manual` -- `['.mp-loader','.mp-native','.mp-poster']` shortcodes to pass `mat` type
       - `native` -- `['.mp-native', …]` DOM selectors for interactive which is traditionally CSS3D (if cors), or otherwise denoted with `ux` and coerced to `atlas` (which is `poster`)  
       - `native3d` -- `[…]` DOM selectors stub for other 3D scenes
       - `parse` *(node)* -- execute text comments
       - `poster` -- `['.mp-poster', …]` DOM selectors to draw texture atlas
       - `tween` -- css styles to differ within frame phase pre/post
       - `unset` -- `['.mp-offscreen']` shortcodes to pass `css` quirks
        

   - ### `rect` *class* ::
   - ### `treeDeep` *( grade, opts )*  ::
   - ### `treeFlat` *( grade, opts )* ::
   - ### `treeGrade` *class* ::
   - ### `treeSort` *( grade )* ::

## `.set`
   Methods to grade and transform sets of elements or properties.
   - ### `box` *( rect, opts )* ::
     Create geometry from element type, and update matrix. May lazily call `loader`.
   - ### `cache` *( asset, uri, data )* ::
   - ### `css` *( rect, frame )* ::
     Accumulate styles and transforms from synthetic bubble/capture phase. Reduce the difference from precepts.
   - ### `fit` *( dummy, group, opts )* ::
     Contain AABB output of `Loader` groups, and provide a callback for other detached chores.
   - ### `inPolar` *( rect, control )* ::
     Return node visibility, to compare with options threshold.
     |false|true|1|2|3|4|
     |--|--|--|--|--|--|
     |empty, control !CONTAINS|control CONTAINS|not empty|tag|visible|in viewport|
   - ### `key` *( grade, rect )* ::
   - ### `loader` *( rect, dummy )* ::
     Pass data to THREE.FileLoader, THREE.SVGLoader, OpenCV...
   - ### `opencv` *( image, group, dummy )* ::
     WASM Module to image process (kmeans > inrange > contours) and create THREE.ShapeGeometry
   - ### `shader` *( canvas, texStep, mat_shader )* ::
     Texture atlas shader for Instanced Mesh
   - ### `use` *( object, update )* ::

## `.step`
   - ### `atlas` *( grade, step )* ::
   - ### `rate` *( grade, step )* ::
   - ### `sync` *( grade, pointer )* ::
     Process `queue` (for `atlas` or `other`), which passes `box` a `rect` to add or update (based on `mat` and `obj`).
   - ### `transform` *( grade, step, paint )* ::

## `.ux`
   User-experience utilities.
   - ### `event` *( e )* ::
     Handle mouse events, with `raycast` metadata
   - ### `events` *{ pointer, raycaster, synthetic, target }* ::
     Current element meta from `raycast`, use by `event` MouseEvent
   - ### `observer` *IntersectionObserver* ::
     IntersectionObserver will `update` elements which exceed `inPolar` threshold
   - ### `raycast` *( e )* ::
     Instanced `atlas` layer maps to `data-idx` of element/rect, and updates carot
   - ### `reflow` *( e )* ::
     Lazily enqueue `update`, from `event` such as resize or scroll
   - ### `render` *( gate )* ::
     Tick a step
   - ### `timers` *{ reflow: [], delay: [], clear(key) }* ::
     value `-1` clears timer, `0` draws frame, `1+` draws frames each time   

## `.var`
   Variables commonly referenced.
   - ### `batch` *#* ::
   - ### `cache` *Map* ::
   - ### `camera` *PerspectiveCamera* ::
     THREE.PerspectiveCamera
   - ### `caret` *Element* ::
     Location of raycast element on `atlas` and visibility in regard to `inPolar`
   - ### `controls` *MapControls* ::
     THREE.MapControls
   - ### `fov` *{ basis, dpr, width, height, z }* ::
     Viewport, offset, and baseline relative unit
   - ### `geo` *BoxGeometry* ::
     THREE.BoxGeometry
   - ### `grade` *class { atlas, group, rects, wait…}* ::
     Current accumulation of DOM selector's output
   - ### `mat` *MeshBasicMaterial* ::
     THREE.MeshBasicMaterial for sides, cloned for front
   - ### `mat_line` *MeshBasicMaterial* ::
     THREE.LineBasicMaterial for back
   - ### `mat_shader` *RawShaderMaterial* ::
     THREE.RawShaderMaterial for texture atlas
   - ### `mat_shape` *MeshBasicMaterial* ::
     THREE.MeshBasicMaterial for OpenCV contours
   - ### `opt` *{ arc, custom, delay, depth, inPolar, selector, update() }* ::
     options for `dat.GUI`
   - ### `renderer` *WebGLRenderer* ::
     THREE.Renderer for `rect.mat` if (poster, atlas...)
   - ### `rendererCSS` *CSS3DRenderer* ::
     THREE.Renderer for `rect.mat` if (native, other...)
   - ### `reset` *`{ margin, transform, imageRendering }`* ::
     reset class for `html-to-image`
   - ### `scene` *Scene* ::
     THREE.Scene
   - ### `time` *{ }* ::
   - ### `tool` *{ }* ::
     - `avg` ::
     - `chain` ::
     - `diffs` ::
     - `dpr` ::
     - `find` ::
     - `march` ::
     - `old` :: dispose of THREE.Group, reset `data-idx`, release listeners
     - `pyr` *( width, height, thumb )* :: returns dimensions scaled to thumb
     - `resort` ::
     - `source` *( el, url, attr )* :: -- sets source of object to fetch offscreen
   - ### `worker` *Worker* ::
     Stub to offload jobs.


---
---


## reference

### grade
Accumulate process data.
* `atlas` -- count of `mat` type `poster`, and coerced ux which is traditionally `native`
* `canvas` -- global canvas
* `cells` -- sqrt of half `maxEls`
* `el` -- selector
* `group` -- THREE.Group for current selector
* `inPolar` -- count of elements at or above view threshold
* `index` -- count invocations of program
* `instanced` -- THREE.InstancedMesh
* `key` -- `{ x, y }` atlas coordinate for empty rect (self, child)
* `maxEls` -- count of all selector children
* `maxRes` -- `cells * minRes` or `16_384`
* `minEls` -- count of elements added, affected by `inPolar` and user events
* `minRes` -- pow ( `fov` / `fov.max` ) * 128
* `osc` -- OffscreenCanvas
* `r_` -- `{ queue, atlas, other }` subset of `rect` elements
* `ray` -- update maps a `rect` data-idx to the `instanceId` for user events
* `rects` -- reference element meta by `data-idx`
* `scroll` -- ~~`{ x, y }`~~
* `txt` -- array of #text nodes that were wrapped
* `wait` -- true when update is busy

### loader
Matches uri and mime against `json|svg|gif|jpg|jpeg|png|webp|webm|mp4|ogv`.
* `File` -- manual class `.mp-loader` outputs paths via `OpenCV` for mimes matching generic+image. Otherwise, THREE.FileLoader is specified but has no output.
* `WEBM|MP4|OGV` -- THREE.VideoTexture
* `.JSON` -- THREE.ObjectLoader, expects a valid object mesh
* `.SVG` -- THREE.SVGLoader
* `.GIF` -- SuperGif, cloned node becomes a CanvasTexture

### mat
Media treatment is determined by tag, manual class, and settings.
* `self` -- generic
* `child` -- generic
* `native` -- CSS3D, for elements of foreign origin (CORS) which html-to-image does not draw
* `poster` -- html-to-image, which native is coerced to (for VR?)
* `loader` -- File, SVGLoader, OpenCV WASM

### precept
Depth of selector tree is determined by a hierarchy of semantics, children, and settings.
* `allow` whitelist -- `.mp-allow,div,main,section,article,nav,header,footer,aside,tbody,tr,th,td,li,ul,ol,menu,figure,address`
* `block` blacklist -- `.mp-block,canvas[data-engine~='three.js'],head,style,script,link,meta,applet,param,map,br,wbr,template,iframe:not([src])`
* `native` CSS3DRenderer -- `.mp-native,a,canvas,iframe,frame,object,embed,svg,table,details,form,label,button,input,select,textarea,output,dialog,video,audio[controls]`
* `poster` html-to-image -- `.mp-poster,canvas,picture,img,h1,h2,h3,h4,h5,h6,p,ul,ol,li,th,td,summary,caption,dt,dd,code,span,root`
* `native3d` environment -- `model-viewer,a-scene,babylon,three-d-viewer,#stl_cont,#root,.sketchfab-embed-wrapper,StandardReality`
* `cors` foreign -- `iframe,object,.yt`
* `unset` quirks -- `.mp-offscreen`
* `manual` user -- `.mp-loader,.mp-native,.mp-poster`

### rect 
Properties of DOM element.
* `atlas` -- FIFO index for InstancedMesh shader
* `bound` -- DomRect with `client:{w,h}` updated from `css` to compare for `ux` change
* `css` -- `{ degree, radian, scale, style: CSSStyleDeclaration, transform }`
* `el` -- DOM element
* `frame` -- last update from `timer`, prevents duplicate transforms
* `inPolar` -- view threshold of element
* `mat` -- fine label, derived from precept lists and manual classes
* `r_` -- coarse label, may be `atlas` or `other`, largely derived from `mat`
* `ux` -- `{ i, o, u }` priority hint from (in) element type, (out+in) css state including pseudo, (update css/box/both) frame differs
* `x` -- atlas x%/100
* `y` -- atlas y%/100
* `z` -- z-Index if set
