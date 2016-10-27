*Wick Roadmap*

**This place is a mess can you even call it a roadmap**

***Project compression***

* Auto convert/compress imported sounds (to ~45-90kbps ogg?) (http://higuma.github.io/ogg-vorbis-encoder-js/)
* Asset list (to avoid duplicates of large binary blobs, esp big sounds+images)
* Minify entire HTML file? (& make sure all libs are minified)

***Game publishing tools***

* Create Ad Integration Support For Mobile and Online Projects
* App export / wick player in app stores / webview generators

***Asset handling***

* Load Images from a URL (cross domain issues? See http://scanova.io/blog/engineering/2014/06/09/fabric-js-slow-rendering-issues-cors/ )
* Record sounds straight from the mic (http://higuma.github.io/ogg-vorbis-encoder-js/ requires HTTPS, github pages has free https using github.io domain)
* Library/tree view
* Manual SVG rasterization
* Custom fonts

***Interface***

* Good tween interface
* Eraser tool
* Polygon Tool
* Create button options
* Line tool
* Background removal tool
* Anchor points
* dang draggable frames by the corner
* Selectable frames + convert frames to symbol
* Zoom box
* sounds streaming in frames
* paste in place
* better Image editing tools (magic wand, slic, break apart, )
* Dropper tool current color display
* Timeframes (frames that stop the playhead and only continue after x amount of time passes)
* Custom cursors on wickobjects hovered over
* "Edit root object scripts" button? (for globals)
* VCam
* Onion skinning optimization
* Better Fabric Interface 
* onRelease/onRollover
* Copy/paste polyfills
* Cropper tool

***Project export***

* Video export
* GIF export (entire project and also individual symbols)
* Exportable/Downloadable objects

***Experimental editor/player features***

* HTML Snippets
* WebVR renderer
* Networked Wick
* Stats.js https://github.com/mrdoob/stats.js/ toggleable performance monitoring
* Physics engine (?)
* Shaders
* HD rasterized SVGs option
* Native Player
* Unity Player? (for VR and also because unity)
* Stretchy player
* Native Editor with node for: proper filesystem stuff (like ctrl-s saves to disk) and built in networking tools/wickserver