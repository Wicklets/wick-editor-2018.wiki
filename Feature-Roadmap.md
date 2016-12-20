***Core***

* Compressed asset lookup table
* HitTest offset/xy tolerance/roundness, & rect rotation (could use https://github.com/jriecken/sat-js?)
* Camera (Might be able to get away with using root object position)
* Player that stretches to fill the whole screen
* Fullscreen mode
* Warning on WickObjects with same names on same frame
* Symbols with no scripts = group, gray/blue border, Symbols with scripts = green border
* Keyboard shortcut for switching between scripting tabs
* Left/right text alignment
* Random range function

***Design stuff***

* Timeline that explains "recursive timelines" better
* Insert frame (add frame between existing frames)
* Copy/paste, drag to move, and drag to stretch frames
* Tweens (implemented, need GUI for tweens still though)
* Mobile Website

***Fancy***

* Sounds streaming in frames (howler.js can do this https://howlerjs.com/)
* Preloaders
* Frame thumbnails
* Mouse rollover/rollout, mouseup events
* Better GIF compression
* New project dialogue 
* Per-pixel effects / shaders
* Controller support
* Tab/code view option for scripts
* Per-pixel hitTest (like this https://github.com/jriecken/sat-js)
* Builtin player runs in editor window instead of separate screen
* Custom fonts

***"External" stuff***

* Networked wick (http://gun.js.org/#step1 gun.js?)
* In-browser tool for Wick project data extraction (images/sounds/scripts etc)
* Web OSC compatibility for Wick 
* WebVR renderer