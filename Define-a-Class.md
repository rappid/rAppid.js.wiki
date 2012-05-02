rAppid.js uses **requirejs** and **inherit.js** to define and extend classes. 

The full qualified name of your class is defined by it's file path. For example:
```
// Path                 Full-qualified Classname
/app/data/MyClass.js -> app/data/MyClass
/app/Example.js      -> app/Example
```

The class definition of `MyClass` could then look like this:
```javascript
define(['app/data/MySuperClass'],function(MySuperClass){
  var someStatic;
  
  // inherit from Model class
  return MySuperClass.inherit('app.data.MyClass',{
      // class constructor
      ctor: function(){
         
         // call super ctor
         this.base.callBase();
      },
      // class methods
      foo: function(){
      
      }
  }
});
```

The first parameter of `define` expects an array of dependencies with their full-qualified class names. In this example we only want to inherit from `app/data/MySuperClass`. The second parameter of `define` takes a function which will return the extended class (`app/data/MyClass`). The function get's all required dependencies as input parameters.

The required class get`s extended with `MySuperClass.inherit(...)`. As first parameter of `inherit` you can set a custom class name, which will be accessible on the prototype of your class instances. 

The second parameter of inherit is a hash, which contains all class methods and static attributes.

###  Test Type of class

To check the type of a class instance, you can use `instanceof`:

```javascript
...
if(myObject instanceof MyClass){
  // do something
}
...
```




