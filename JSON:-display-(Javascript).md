`display.json` is the set of data sent to flexwalker.js as localized data.

Quick notes:
* Any property in `display.json` which has a capital J and an underscore as the start of the key (`J_parent`) is expecting a complete jQuery selector (ie, `.myclass`) whereas properties which seem to be asking for a selector without the `J_` want the plain value (`myclass`).

## Top Level Properties

#### use
_string_  
Set to `false` to prevent flexwalker.js from being enqueued.

#### debounce
_number_  
Time in miliseconds to wait before doing the resize functions. Note, this really should be a delay and not a debounce, need to check.

#### js
_array_  
Put handles to other JS scripts in here to require them to load before this script does.

#### toggle
_string_  
Class of the menu toggler used when menu switches from normal display to mobile display.

#### dom
_array of dom objects_  
DOM manipulations carried out after the browser is resized.

#### env
_object_  
Environment variables, used to determine breakpoints and add classes to objects

#### toowide
_object_  
Tests to see if `J_measure` is too wide to fit in `J_against`, and adds a class to `J_addto` if true

#### menuscreen
_object_  
Adds a div which can be used as a screen behind toggled menu, and how to test whether to show and hide

#### forceclick
_object_  
Captures clicks on `J_selector` and sets the window location to the attribute specified from the child specified.

#### resizehide
_object_  
Contains an array of items to find and hide when screen is resizing. Not completely smooth at this point!

#### togglerstateclass
_object_  
Adds a class describing the state of `J_toggle` to the selected items. Useful instead of hard-coded breakpoints, potentially.

#### modifymenu
_object_  
Run once after this JS loads, it adds new items to the DOM as configured.