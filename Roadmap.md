The Fizzle Roadmap
==================

The sections below are all list items that will potentially receive effort
or document the direction of the library.

Non-prioritized list of work
----------------------------

* an 'extras' folder under examples where more integrated examples could live:
    * physics integration
    * multiplayer networking sample

* long-form written tutorials on how to set things up and get things working

* consider making the following areas their own sub-package:
    * components
    * fonts
    * textures
    * renderables (and primitives)
    * utils package for camera, shaders
    * animation for skeletons

Module specific
---------------

* **graphicsprovider**
    * only contains what's needed by fizzle at present but should be fleshed out more so that clients need not pull in gl libraries themselves.

* **input/glfwinput**
    * better joystick management to handle detection of joysticks and plug/unplug events

* **ui**
    * themes
        * shader registry that can provide custom shaders for widgets
        * textures if necessary
        * custom draw and renderable creation functions that can be set by client code
    * widget work needed:
        * visible/not-visible flags
        * vertical/horizontal layout widget
        * edit fields
        * multiline label fields
        * numerical sliders

