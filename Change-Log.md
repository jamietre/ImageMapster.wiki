5/17/2011 1.0.11 (unreleased)

* add "onConfigure" event
* minor performance improvements: cache area selectors, consolodate indexes, optimize for loops
* cleanup in VML mode, use 2nd VML layer to minimize selects
* finally fix IE9 canvas support (fader problem with IE timer)
* enable fading in most IEs (all except 8 apparently)
* fix flickering on fades when moving quickly
* added "altImage" option
* added onConfigured callback
* fixed problems with cleanup (not removing wrap)
* added failure timeout for configure
* very untested right now

5/12/2011 1.0.10

* ignore errors when binding mapster to invalid elements
* minor performance improvements
* fixed command queue problem (broke in 1.0.9) for commands issued after bind, but before image is ready
* enhanced tests

5/10/2011 1.0.9

* added "unbind" option to remove mapster from an image
* add 'options' option
* add 'rebind' option
* add isDeselectable option
* handle exceptions better (when acting on unbound images)
* add 'get' method to retrieve selections
* add unbind options
* clear command queue after processing 

5/5/2011 Released 1.0.8

* Handle problem when "img.complete" is not true at config time and "set" commands are issued after initial config call but before config is complete. Queue any "set" commands and process them after the timer callback.
* Pass listTarget to onClick callback even when !isSelectable (previously passed null)
* Pass ref to toolTip element on callback
* Don't show tooltip again if the one for an area is already displayed
* Add singleSelect option - clears any other selected item when a new item is selected

4/27/2011 Released 1.0.6

Bugfixes:

* Problem when not using mapKey 
* staticState=false not working

4/26/2011 Released 1.0.5

* Corrected jquery attribute selector (not using quote marks)
* added area persistence behavior options
* tooltips not working in Firefox - bug in area data management. Deprecated use of jquery.data for passing area-specific options, added "areas" option to replace
* fixed "showToolTip" default property name (was showToolTips) - should have had no effect

4/20/2011 Released 1.0.4

* allow using jQuery object for toolTip text

(1.0.3)

* missing preventDefault on click (post refactor issue)

4/20/2011 Released 1.0.2

* fixed tooltip in IE6

4/19/2011 Released 1.0.0

* refactored from remaining old to use a clean namespace

* added simple mouseover dialog
