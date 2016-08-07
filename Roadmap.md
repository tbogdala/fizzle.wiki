The Fizzle Roadmap
==================

The sections below are all list items that will potentially receive effort
or document the direction of the library.

Push for tagged releases
------------------------

* The 'development' branch is going through large API breaks in order to get ready
for tagged releases. The idea is that I will still potentially break API's 
until we get to v1.0, but at least there will be a change log and update guide.

Non-prioritized list of work
----------------------------

* an 'extras' folder under examples where more integrated examples could live:
    * physics integration
    * multiplayer networking sample

* long-form written tutorials on how to set things up and get things working


Module specific
---------------

* **graphicsprovider**
    * only contains what's needed by fizzle at present but should be fleshed out more so that clients need not pull in gl libraries themselves.

* **input/glfwinput**
    * better joystick management to handle detection of joysticks and plug/unplug events
