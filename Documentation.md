## Virtual Attributes
Sometimes you need attributes which are calculated out of other attributes. The following example shows how to do this:
```js
var Person = Bindable.inherit({
   fullName: function(){
      return this.$.firstname + " " + this.$.lastname;
   }.on('firstname','lastname')
});
```
In this example we define fullName as virtual attribute, which is a simple string concatenation. 
Through the definition of on('firstname','lastname') we tell the class that this is a virtual attribute which should be re-calculated every time the firstname or the lastname changes.

You can also bind your virtual attributes on other virtual attributes. For example:
```js
var Person = Bindable.inherit({
   fullName: function(){
      return this.$.firstname + " " + this.$.lastname;
   }.on('firstname','lastname'),
   nameWithTitle: function(){
      return this.$.title + " " + this.$.fullName; 
   }.on('fullName','title')
});
```

## Bindings
Bindings are used to keep attributes of different objects in sync. They can be created in code or declarative in XML. Usually you will use bindings to bind model attributes on view attributes and the other way around.

The initial value of a binding can be declared in the initialize-method in the script tag or somewhere in a parent element.
```javascript
// initialize function in script tag
function(){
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

### Binding-Paths

Usually you work with models which are from type **Bindable**. To access attributes of models and also submodels in an easy way **rAppid:js** allows you to use paths for bindings. Imagine you have the following model defined:

```javascript
// initialize function in script tag
function(){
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

In this way you can also access **virtual attributes**.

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