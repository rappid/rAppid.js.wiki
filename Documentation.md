This page documents all core concepts and their usage.

## Bindings

Bindings are used to keep the view and model in sync. They can be created in code or declarative in XML. Usually you will use bindings to bind model attributes on view attributes and the other way around.

The initial value of a binding must be declared in the initialize-method in the script tag or somewhere in a parent element. Otherwise rAppid:js won't find the binding scope. 
```javascript
// initialize function in script tag
initialize: function(){
   this.set('containerClass','my-class');
   this.set('name', 'Bob');
}
```
The values can then be accessed as follows:
```html
<div class="{containerClass}">
   Hello {name}!
</div>
```
Every change of a value will trigger a **change**-Event, which causes a re-rendering of the specific view-attribute.

Usually you work with models which are from type **Bindable**. To access attributes of models and also submodels in an easy way **rAppid:js** allows you to use paths for bindings. Imagine you have the following model defined:

```javascript
// initialize function in script tag
initialize: function(Bindable){
   var address = new Bindable({
      street: 'Some Street 11',
      city: 'Some City'
   });
   this.set('person',new Bindable({
      firstname: 'Bob',
      lastname: 'Bobsen',
      address: address
   }));
}
```
To access the attributes of person, you just have to chain the attributes:
```html
<div>
   Hello {person.firstname}!
   <br/>
   You live in {person.address.city}
</div>
```
Because _address_ is from type **Bindable** every change of the _city_ attribute is automatically propagated to the view. The same happens, if _address_ is changed or _person_ itself. If _person_ has no _address_ or _address_ no _city_, NULL is returned and nothing is displayed.

### Static Bindings
Sometime you have attributes where no changes are excepted. To make the rendering of these attributes more performant you can use static bindings `${binding.path}`. Static bindings just read out the value of the binding path and render it without registering event handlers. For example:

```html
<div>
   You live in ${person.address.city}
</div>
```

### Using functions inside Bindings
You can also access functions inside bindings. For example, think of a fullName method inside the person model, which returns the first- and lastname of the person.
```js
var Person = Bindable.inherit({
   fullName: function(){
      return this.$.firstname + " " + this.$.lastname;
   }.onChange('firstname','lastname')
});
```
To access this function we just need to write the following binding.
```html
<div>
{person.fullName()}
</div>
```
Through the definition of `onChange('firstname','lastname')` we tell the binding that it should be re-calculated every time the _firstname_ or the _lastname_ changes.

**Using parameters**

You can also pass parameters to a function binding. The following types are allowed:
* Strings: 'myString' (Important: Use only _'_ not _"_)
* Numbers: 123
* Bindings like `{a.b.c.d()}`
* Static Bindings like `${a.b.c()}`

If you are using a binding as parameter every change of the binding, will trigger the function and so the parent binding.
See I18n section for examples.

### Two-Way Bindings

Two-Way bindings are mostly used to propagate changes of view attributes back to the model. The following example shows how to define two-way bindings.
```html
<div>
   <input type="text" value="{{person.firstname}}"/>
   <input type="text" value="{{person.lastname}}"/>
   <br/>
   <input type="text" value="{{person.address.city}}"/>
</div>
```
When the user types something in the input element, the changed value is propagated to the defined attribute of the person model.

**Note:** This works only if all bindable attributes in the path are set. In this case _person_ and _person.address_