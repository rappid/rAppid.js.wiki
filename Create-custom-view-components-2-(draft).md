## Understanding view components

In most cases a view component consists of a layout and some logic behind that layout. To keep the structure and the logic separated a component is split up into two files.

1. **The XAML file** which defines the layout and children of the component
2. **The Code-behind file** which handles events, loads data, controls rendering of attributes, talks with injected services

Both files represent classes, where the XAML class inherits from the code-behind class.
The code-behind file should inherit from `js.ui.View` which represents the base for all HTML view components.

Inside the XAML file HTML and every other component can be used. This makes the code highly reusable. Through the decoupling of structure and logic it's also possible to create different views for one code-behind file.

## Default attributes

Every component has default attributes which should be defined by overriding the "defaults" property in the code-behind file. This is helpful for generating the documentation and schema file and it is important when using bindings on the attributes in the XAML file.
 
The following default attributes are inherited from `js.ui.View`:

* **tagName**: "div" - the tagName that the component renders
* **componentClass**: "" - the CSS class that is added to the rendered node 

There are some more attributes that can be looked up in the docs.

## The initialization process

Before a view component is rendered it get's initialized. In this process the bindings are evaluated, children are created and the annotated services are injected.
The last method that is called is `_initializationComplete()`. 

When you need to work with binded attributes or injected services, override this method. When overriding be sure to first call `this.callBase()`. After this all attributes and injected services are ready to use.

```
...
_initializationComplete: function(){
   this.callBase();
   // now bindings and injected services are ready
}
...
```

When the initialization process is done the component get's rendered. 

# Rendering

Every Component has a render method which returns a DOM element. Usually this method doesn't need to be overridden. 
The render method creates a DOM node with the given tagName, renders all attributes for this node and adds the DOM event handlers to the element.  

## Rendering single attributes

To define how a single attribute is rendered, rAppid.js provides a generic render method. 
Let's say we have a attribute named **loading** which is true or false. And we want to add a css class "loading" to the component every time the attribute is set to true.
To do this we just need to add a method `_renderLoading` in the code behind file. The code for adding and removing the css class could then look like this:

```
...
_renderLoading: function(loading, wasLoading){
   if(loading) {
      this.addClass('loading');  
   } else {
      this.removeClass('loading');
   }
}
...
```

## Rendering Using bindings

Inside the XAML file bindings can be used to render DOM attributes or to control sub components. Let's say we have a component that calculates some value out of two other and renders the calculated result.

The XAML of such component could look like this.

```
<view:CalculatorClass xmlns:view="app.view" xmlns="http://www.w3.org/1999/xhtml">
   <span>{a} x {b}</span> 
   <span> = </span>
   <span>{multiply(a, b)}</span>
</view:CalculatorClass>
```

The code behind file contains the logic for calculating the value. Here the attributes "a" and "b" are multiplied.

```
define(["js/ui/View"], function(View){

  return View.inherit('app.view.CalculaterClass', {
    defaults: {
      a: 0,
      b: 0
    },
    multiply: function(a, b){
       return a * b;
    }
  });
})

```

to be continued ...