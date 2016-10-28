**This place is a mess can you even call it a roadmap**

***Project compression***

* Auto convert/compress imported sounds (to ~45-90kbps ogg?) (http://higuma.github.io/ogg-vorbis-encoder-js/)
* Asset list (to avoid duplicates of large binary blobs, esp big sounds+images)
* Minify entire HTML file? (& make sure all libs are minified)

***Game publishing tools***

* Create Ad Integration Support For Mobile and Online Projects
* App export / wick player in app stores / webview generators

***Asset handling***

* Load Images from a URL (cross domain issues? See http://scanova.io/blog/engineering/2014/06/09/fabric-js-slow-rendering-issues-cors/)
* Record sounds straight from the mic (http://higuma.github.io/ogg-vorbis-encoder-js/ requires HTTPS, github pages has free https using github.io domain)
* Library/tree view
* Manual SVG rasterization
* Custom fonts

***Tools***

* Eraser tool
* Polygon Tool
* Background removal tool
* Line tool
* Crop tool
* Dropper tool current color display
* Zoom box

***Interface***

* Replace right click menu with this: http://swisnl.github.io/jQuery-contextMenu/demo.html
* Good tween interface
* "Create button" (makes a symbol with frames for mouse rollover and release) (like flash!)
* Anchor points
* stretchable frames (by corners)
* Selectable frames + convert frames to symbol
* sounds streaming in frames
* paste in place
* Timeframes (frames that stop the playhead and only continue after x amount of time passes)
* Custom cursors on wickobjects hovered over
* "Edit root object scripts" button? (for globals)
* Onion skinning optimization
* Better Fabric Interface 
* Copy/paste polyfills
* VCam + camera position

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