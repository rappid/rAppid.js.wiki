The Datasource in rAppid.js provides an abstract, complexe interface which should enable to connect to any kind of data source. While designing the interface we always took an eye on connecting

* to web services
* to LocalStorage
* and even to data bases

Using the data source should be transparent to the developer, so that he can replace the concrete data source implementation, without changing the written source code. It enables to access data on the client via a web-services and during [[node-rendering]] with a MongoDbDataSource for example.

## DataSource.Context

## DataSource.Processor

## DataSource.FormatProcessor


Currently there are an abstract DataSource implementation and a `RestDataSource` implementation which can handle `JSON`. XML can be easily used by adding a new FormatProcessor. 

