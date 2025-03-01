# mpos
For more abstract information, view the [Welcome](https://github.com/KurtPachinger/mpos-precept#mpos-precept) or [Process Flow](https://github.com/KurtPachinger/mpos-precept/wiki/Process-Flow).

## `.fnVar`
Utility for `tool` to map scope, and act as an access gateway.

## `.init`
Initialize scene, containers, and EventListeners. Accepts a **_`{scene, camera, renderer}`_** to assist imports as a proxy.

## `.mod`
   - `add` — [Traverse HTML nodes](https://github.com/KurtPachinger/mpos-precept/wiki/Process-Flow#precept-grade) and then update `grade`. Remove old objects and create atlas.
   - `precept` — [Criteria to filter DOM node](#precept), by matching selector. Traversal further imposes limits upon depth, children, and size.
       - `allow` — `['.mp-allow', …]` Proceed as structural hierarchy
       - `block` — `['.mp-block', …]` Blacklist unsafe element
       - `cors` — `['iframe','object','.yt']` Use CSS3DRenderer if foreign object won't coerce to canvas
       - `manual` — Minor subset of classes, for user to specify type (`mp-loader, mp-native, mp-poster`)
       - `native` — `['.mp-native', …]` Interactive media type with frequent usage
       - `native3d` — `[…]` Stub to relay other 3D scene
       - `parse` — Execute comment which begins `//__THREE__`
       - `poster` — `['.mp-poster', …]` Draw texture atlas
       - `tween` — CSS styles to differ, pre/post the frame phase of bubble/capture
       - `unset` — `['.mp-offscreen']` Quirk or convenience
   - `rect` — [State of element grade](#rect), including: index/uv, major/minor, style/bound, transform.
   - `treeDeep` — Traverse element children and `grade` by `precept` match.
   - `treeFlat` — Index elements, wrap non-block, and parse scripts.
   - `treeGrade` — [State of DOM rects](#grade), including: Sets/Groups, events/queue, time/frame.
   - `treeSort` — Tail pass to revise `grade` using accumulate values.

## `.set`
   Methods to grade and transform sets of elements or properties.
   - `box` —  Create geometry from element type, and update matrix. May lazily call `loader`.
   - `cache` — store of objects from loader
   - `css` —  Accumulate styles and transforms from synthetic bubble/capture phase. Reduce the difference from precepts.
   - `fit` —  Contain AABB output of `Loader` groups, and provide a callback for other detached chores.
   - `inPolar` — Return node visibility, to compare with options threshold.
     |false|true|1|2|3|4|
     |--|--|--|--|--|--|
     |empty, control !CONTAINS|control CONTAINS|not empty|tag|visible|in viewport|
   - `key` — Map `rect.idx` to `rect.major`, primarily for atlas uv iterator and instanced.count
   - `loader` — Pass data to THREE.FileLoader, THREE.SVGLoader, OpenCV...
   - `opencv` — WASM Module to image process (kmeans > inrange > contours) and create THREE.ShapeGeometry
   - `shader` — Texture atlas shader for Instanced Mesh
   - `use` — Utility to pass through manual matrix updates

## `.step`
   - `atlas` —
   - `rate` —
   - `sync` — 
     Process `grade queue` (for `atlas` or `other`), which passes `box` a `rect` to add or update.
   - `transform` — *( grade, step, paint )*

## `.ux`
   User-experience utilities.
   - `event` — 
     Handle mouse events, with `raycast` metadata
   - `events` — 
     Current element meta from `raycast`, use by `event` MouseEvent
   - `observer` — 
     IntersectionObserver will `update` elements which exceed `inPolar` threshold
   - `raycast` — 
     Instanced `atlas` layer maps to `data-idx` of element/rect, and updates carot
   - `reflow` — 
     Lazily enqueue `update`, from `event` such as resize or scroll
   - `render` — 
     Tick a step
   - `timers` — 
     Value `-1` clears timer, `0` draws frame, `1+` draws frames each time   

## `.var`
   Variables commonly referenced.
   - `batch` —
   - `cache` —
   - `camera` —
     THREE.PerspectiveCamera
   - `caret` —
     Location of raycast element on `atlas` and visibility in regard to `inPolar`
   - `controls` —
     THREE.MapControls
   - `fov` —
     *{ basis, dpr, width, height, z }* Viewport, offset, and baseline relative unit
   - `geo` —
     THREE.BoxGeometry
   - `grade` — *class { atlas, group, rects, wait…}*
     Current accumulation of DOM selector's output
   - `mat` —
     THREE.MeshBasicMaterial for sides, cloned for front
   - `mat_line` —
     THREE.MeshBasicMaterial for back
   - `mat_shader` —
     THREE.RawShaderMaterial for texture atlas
   - `mat_shape` —
     THREE.MeshBasicMaterial for OpenCV contours
   - `opt` — *{ arc, custom, delay, depth, inPolar, selector, update() }*
     options for `dat.GUI`
   - `renderer` —
     THREE.WebGLRenderer for `rect.mat` if (poster, atlas...)
   - `rendererCSS` —
     THREE.CSS3DRenderer for `rect.mat` if (native, other...)
   - `reset` — *`{ margin, transform, imageRendering }`*
     reset class for `html-to-image`
   - `scene` —
     THREE.Scene
   - `time` *{ }* —
   - `tool` *{ }* —
     - `avg` —
     - `chain` —
     - `diffs` —
     - `dpr` —
     - `find` —
     - `march` —
     - `old` — dispose of THREE.Group, reset `data-idx`, release listeners
     - `pyr` — **_( width, height, thumb )_** returns dimensions scaled to thumb
     - `resort` —
     - `source` — **_( el, url, attr )_** 
       sets source of object to fetch offscreen
   - `worker` — **_Worker_**
      Stub to offload jobs.


# Reference

## precept
Match element `rect.major` via a hierarchy of semantics as `atlas/other`.
   - `allow` whitelist — `.mp-allow,div,main,section,article,nav,header,footer,aside,tbody,tr,th,td,li,ul,ol,menu,figure,address`
   - `block` blacklist — `.mp-block,canvas[data-engine~='three.js'],head,style,script,link,meta,applet,param,map,br,wbr,template,track,source,iframe:not([src])`
   - `native` CSS3DRenderer — `.mp-native,a,canvas,iframe,frame,object,embed,svg,table,details,form,label,button,input,select,textarea,output,dialog,video,audio[controls]`
   - `poster` texture atlas — `.mp-poster,canvas,img,picture,figcaption,h1,h2,h3,h4,h5,h6,p,ul,ol,li,th,td,summary,caption,dt,dd,code,span,root`
   - `native3d` environment — `model-viewer,a-scene,babylon,three-d-viewer,#stl_cont,#root,.sketchfab-embed-wrapper,StandardReality`
   - `cors` foreign taint — `iframe,object,.yt`
   - `unset` quirks — `.mp-offscreen`
   - `manual` user specified — `.mp-loader,.mp-poster,.mp-native`
   - `tween` discrete styles to differ — `width,height,border,margin,padding,top,right,bottom,left,position,flex,display,visibility,opacity,mask,filter,mix-blend-mode,background-blend-mode,color,background,font,text-align,float,border-radius,box-shadow,animation,transition`

Match element `rect.minor` to determine the functional output.
   - `self` — generic
   - `child` — generic (has siblings)
   - `native` — coerced by media usage (form) and restrictions (CORS)
   - `poster` — texture atlas for common elements, with various qualities
   - `loader` — an object or file requires additional resources

Match `loader` adds objects from `uri/mime` that filter `json|svg|gif|jpg|jpeg|png|webp|webm|mp4|ogv`.
   - `File` — manual class `.mp-loader` outputs paths via `OpenCV` for mimes matching generic+image. Otherwise, THREE.FileLoader is specified but has no output.
   - `WEBM|MP4|OGV` — THREE.VideoTexture
   - `.JSON` — THREE.ObjectLoader expects valid mesh
   - `.SVG` — THREE.SVGLoader with minimal divisions
   - `.GIF` — frames from `gifuct` are pre-rendered and `imageData` is freed

## grade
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

## rect 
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
