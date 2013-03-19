# Datasource

The Datasource in rAppid.js provides an abstract, complexe interface which should enable to connect to any kind of data source. While designing the interface we always took an eye on connecting

* to web services
* to LocalStorage
* and even to DataBases

Using the data source should be transparent to the developer, so that he can replace the concrete data source implementation, without changing the written source code. It enables to access data on the client via a web-services and during [[node-rendering]] with a MongoDbDataSource for example.

## Concepts

Before going into the depth of DataSources some terms and concepts have to be clarified.

* `DataSource`: store and retrieve data
* `[[Bindable]]`: A thing which can be bound to components triggering events on data change
* `Entity`: A bindable, with a schema defining the structure 
* `Model`: An entity resource which can be loaded from, saved to and deleted from a `DataSource`
  
Just keep the following inheritance in mind:

```
Bindable <-- Entity <-- Model
Entity: Bindable + Schema
Model: Entity + Load/Save/Delete
```

## Working with Models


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

