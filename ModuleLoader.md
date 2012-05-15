The ```ModuleLoader``` is a UIComponent from the package ```js.core``` which loads independent parts of the application - called modules - at runtime into its views. The load action can be triggered either by a defined routed or invoked manually.

The following XAML shows the declaration of an application containing a router with the ```cid="router"``` and a ModuleLoader which binds its router attribute to those.

## Configure modules

The ModuleLoader defines two modules with the ```js.conf.Module``` tag which references a ```moduleClass``` by it's full qualified name. The route attribute is transformed into a new route which triggers the loading of the module.

## ContentPlaceHolder

Because the ModuleLoader is an ```UIComponent``` it can contain visual components as children. Inside the ModuleLoader one or more ```ContentPlaceHolder```s has to be defined. If a module is loaded, the content from the module is set into the corresponding ContentPlaceHolder. In addition to ContentPlaceHolders each UIComponent and html tags can be used. In the example a html ```header``` tag is used to hold the logo. 

```xml
<?xml version="1.0"?>
<js:Application xmlns="http://www.w3.org/1999/xhtml"
                   xmlns:js="js.core" xmlns:ui="js.ui" xmlns:conf="js.conf">

    <js:Router cid="router" />
        
    <js:ModuleLoader router="{router}">

        <conf:Module name="articles" moduleClass="app.module.Articles" route="^articles.*$"/>
        <conf:Module name="details" moduleClass="app.module.Detail" route="^article\/(\d+)$"/>

        <header>
             <a href="#" id="logo" />
             <ui:ContentPlaceHolder name="nav">
        </header>

        <ui:ContentPlaceHolder name="main" />
    </js:ModuleLoader>

</js:Application>
```

## Define a Module