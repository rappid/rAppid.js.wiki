# XAML

XAML stands for Extensible Application Markup Language and is the way of defining views based on HTML and ready to use components in rAppid:js. 

XAML is [XML](http://en.wikipedia.org/wiki/XML) and so we could make use of 
* Namespaces
* Schemas / Validation
* Generation and transformation of views

## The basics

XML is a markup language defined by text characters, which forms either `markup` or `content`. XML is specified by the [W3C](http://www.w3.org/) and used to define many languages of the internet - e.g. HTML5, SVG, RSS and hunders more. The markup is enclosed in `<` and `>` chars or between `&` and `;` - the rest of the document is content. 

### Element

XML consists of Elements (e.g. `<p>An Element</p>`) which are defined by a start-tag `<tag>` and the matching end-tag `</tag>`. The content between the tags can consist of text and Elements, which are called child elements. If there are no children of the element the element can be defined as empty-element-tag `<tag />`.

### Attribute

Each elements can have a set of attributes, which are a combination of key and value influencing the behavior of the element. The attributes are written as `<p class="foo" />` either in the start tag or the empty-element-tag.

### Namespace

Each element of an xml document consists of a `namespaceUri` and a `localName` defining the full qualified name of the element. A namespace is declared using the `xmlns` attribute in the element node, mostly the root Element of the XML document and is inherit to all it's children until a new `xmls` declaration is found. Beside the default namespace defined using the `xmlns` more namespaces can pre-defined using a `prefix` with `xmlns:uniquePrefix="my.namespace.uri"`.

## Usage in rAppid:js

Because rAppid:js is a Javascript Web MVC Framework the Views are defined in XHTML. The default namespace uri for every view component must be `http://www.w3.org/1999/xhtml` to allow the usage of all HTML5 elements.

### Code- behind

If you start using rAppid:js by scaffolding an application with the following command

```  
rappidjs create app App /path/of/my/application/root
```

you'll find an `App.xml` and an `AppClass.js` inside the public directory of your application root (see [[Project]]). The `App.xml` is the main application XAML and the the `AppClass.js` the corresponding code behind file.

```
<?xml version="1.0"?>
<app:AppClass xmlns="http://www.w3.org/1999/xhtml"
               xmlns:js="js.core" xmlns:ui="js.ui" xmlns:app="app">
    <div class="container">
        Your Application {appName} is running!
    </div>
</app:AppClass>
```

The root element of the `App.xml` defines the default namespace `http://www.w3.org/1999/xhtml` and the three more namespaces. Each of the namespace declaration has a prefix and a namespace uri (beside the default namespace), which maps to a directory under the public folder of your application root. 

The prefix `js` maps to the namespace uri `js.core` which stands for the directory `js/core` inside the public folder. The prefix `app` maps to the namespace uri `app` which stands for the directory `app` where all you application code should be located.

#### Relation between View and Code-behind 
