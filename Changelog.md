# Changelog

## 0.3.4
* added "build" command to create packaged and optimized builds
* added "exclude" option for clone method
* added linked sources to lib folder
* added enabled attribute for input elements
* added scrollToIndex attribute for VirtualItemsView
* invisible elements are now removed from the DOM (no "hide" class needed anymore)
* fixed tab handling for iOS browsers
* fixed syntax issues of older iOS browsers


## 0.3.3

* fixed .clone() method to create new cloned instance -> new inherit.js version
* removed unused UIComponents class
* refactored content.ref into content.name
* simplified Dialog, ESC & Enterkey for Dialog
* added RadioGroup
* Simplified usage of Field in combination with input elements, eg. field:Text, field:Password, field:RadioGroup
* fixed Binding initialization
* added Entity (server side) validation
* Implemented key handling and selection handling in VirtualItemsView -> DataGrid + TileList
* Updated rappidjs.com
* Fixed a lot of minor bugs

## 0.3.2

* Simplify usage of Template and Content
* Implemented .clone() and .sync() for Bindable and List
* New components
    VirtualItemsView
    DataGrid
    TileList
    Checkbox
    Radio
    Field
* Fixed some minor issues in bindings
* support for not() in bindings
* Added Nodejs >= 0.8 support
* Added TypeResolver for polymorphic associations in schema 
* Implemented a head manager

## 0.3.0

* Bootstrap applications with one line
* SystemManager is now Stage
* Added WindowManager which supports modal dialogs
* fixed component creation at runtime
* support for hash redirects
* rappidjs doc command

## 0.2.9

* injectable MessageBus

## 0.2.8

* refactored addComponent to addChild
* support of SVG
* js.ui.ListView
* new way to add event listeners for DOM events
* allow #! urls to be used
* requirejs 2.0 -> error handling 

## 0.2.7 - 0.1.0

* Stuff we didn't documented