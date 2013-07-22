# Injection

Injection is a powerful feature where you require objects from a specified type and get them. This allows to work with different implementations for the browser, node or in test caces and replaces the static methods `MyClass.createInstance()`, because those wouldn't work on node*. 

~~*Injection is currently available only for `Component`s and must be declared inside your application.~~ 
External injection will be available soon.*

Injection is available by default for all `Component`s and for `Bindable`s that are setup on the `Bus`

## Setup injection in your application

```
<js:Application xmlns:js="js.core" xmlns:conf="js.conf">
    <js:Injection>
         <js:I18n locale="en_EN" />
         <conf:Configuration type="js.data.LocalStorageDataSource" singleton="true" />
    </js:Injection>
</js:Application>
```

This creates a new instances of I18n and adds it to the injection container. Also a configuration is added which configures the injection container to allow the creation of js.data.LocalStorageDataSource if no instance from requested type is available.

## Adding named instances

A named instances can be added at runtime using the following code.

```js
var myInstance = new MyClass();
this.$stage.$injection.addInstance("globalName", myInstance);
```

## Require injection

A requirement for injection can be defined in each component with the `inject` definition. The definition is a  `Object` taking the name under which the injected object will be available as `key` and the requested type as value. The requested type can either be a `String` for named instances or a factory.

The following example shows how a `DataSource` and a named instance will be injected:

```
define(['js/core/Module', 'js/data/DataSource'], function(Module, DataSource) {

    return Module.inherit({

        inject: {
             api: DataSource,    // will inject the LocalStorageDataSource as this.$.api
             foo: "globalName"   // will inject the manually added MyInstance as this.$.foo
        },

        initialize: function() {
              console.log([this.$.api, this.$.foo]);
        }

    });

});
```

\* Of cause would static methods work on node, but these class methods are shared by all application instances rendered parallel on node. 

## Injection for Bindables

The application global scope is the `Stage`. It's available by default for all `Component`s created with XAML or with the `createComponent` method. To make `Injection` available for `Bindable`s theses instances must be setup via the `Bus` either from an component or from a bindable that is already setup.  

For example image the following specific Bindable

```
define(["js/core/Bindable", "js/core/Bus", "js/core/I18n"], function(Bindable, Bus, I18n) {

    return Bindable.inherit("app.MyBindable", {

        inject: {
            bus: Bus,
            i18n: I18n
        },

        _postConstruct: function() {
            // injection completed -> stage available
        },

        _preDestroy: function() {
            // before stage & injected types removed
        }

    });
});
```

For example the following app declared the injection.
```
<app:MyApp xmlns:js="js.core" xmlns:app="app">
    <js:Injection>
         <js:I18n locale="en_EN" cid="myI18n"/>
    </js:Injection>
</app:MyApp>
```

The code behind file of the application.
```
define(["js/core/Application", "js/core/Bus", "app/MyBindable"], function(Application, Bus, MyBindable) {
    return Application("app.MyApp", {

         inject: {
              bus: Bus // make the bus available as this.$.bus
         },

         start: function() {

              var b = new MyBindable();
              console.log(b.$.i18n); // undefined

              this.$.bus.setUp(b);
              console.log(b.$.i18n, b.$.18n === this.$.myI18n); // i18n from application, true

              this.callBase();
         }

    });
});
```


