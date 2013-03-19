# Datasource

The Datasource in rAppid.js provides an abstract, complexe interface which should enable to connect to any kind of data source. While designing the interface we always took an eye on connecting

* to web services
* to LocalStorage
* and even to DataBases

Using the data source should be transparent to the developer, so that the concrete data source implementation can be replaced, without changing the written source code. It allows to access data on the client via a web-services and during [[node-rendering]] with a MongoDbDataSource for example.

## Concepts

Before going into the depth of DataSources some terms and concepts have to be clarified.

* `DataSource`: store and retrieve data
* `[[Bindable]]`: A thing which can be bound to components triggering events on data change
* `Entity`: A bindable, with a schema defining the structure 
* `Model`: An entity resource which can be loaded from, saved to and deleted from a `DataSource`
* `Collection`: An list of model resources which can be loaded from a `DataSource`
  
Just keep the following inheritance in mind:

```
Bindable <-- Entity <-- Model
Entity: Bindable + Schema
Model: Entity + Load/Save/Delete
List <-- Collection
```

## Using a DataSource

This part explains how to work with models and collections. For fetching and saving models or collections, rAppid.js follows the [Active Record pattern](http://en.wikipedia.org/wiki/Active_record_pattern) and [REST](http://en.wikipedia.org/wiki/REST).

### Instantiation of a model 

Before a model can be fetched or saved an instance must be created by the DataSource.

```js
var dataSource = new RestDataSource(); // mock instantiation of a dataSource

var newPerson = dataSource.createEntity(PersonClass); // creates a person instance without an id
var person = dataSource.createEntity(PersonClass, 1); // creates a person instance with id = 1

```
 

### Fetching a model

To fetch a model the instance must be instantiated with an ID in the given dataSource. The model data can then be easily fetched like this:

```js

person.fetch({}, function(err){
  // callback
});

```

The first parameter is an option object which can contain extra query parameters or dataSource specific options.

If the model is already fetched the callback is called immediately.

### Saving a Model

To update or save a new a model the common *save* method is used. rAppid.js differentiates internally between new and existing models by checking the ID field. 

```js

var newPerson = dataSource.createEntity(PersonClass); // creates a person instance without an id
var person = dataSource.createEntity(PersonClass, 1); // creates a person instance with id = 1

/** creates a new person. After creation the ID field is set */
newPerson.save(null, function(err, model){
  // callback
});



/** updates the existing model with ID 1 */
person.set('firstName','Adam');

person.save(null, function(err, model){
  // callback
});
```

### Loading a Collection


## DataSource classes

### DataSource.Context

### DataSource.Processor

### DataSource.FormatProcessor

## RestDataSource
### Save

```
model.save(options, callback) -> model.$context.saveModel(model, options, callback);
processor = DataSource.getFormatProcessor('create' || 'update');
processor.saveSubModels(model, options, cb);

uri = DataSource.gateway + context.getPathComponents() + DataSource.getPathComponentsForModel(model);
params = _.defaults(context.getQueryParameter(), DataSource.getQueryParameter());

data = mode.prepare(model.$);
data = processor.serialize(data);

payload = formatProcessor.serialize(data);

AJAX

handleCreationSuccess() || handleUpdateSuccess() || handleSaveError()
```


Currently there are an abstract DataSource implementation and a `RestDataSource` implementation which can handle `JSON`. XML can be easily used by adding a new FormatProcessor. 
