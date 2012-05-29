# rAppid.js - the way you want to do it.
## Introduction

rAppid.js is a declarative JavaScript web application for rapid web application development. It uses XML to define the structure of applications, modules, components and views and JavaScript for the business logic of the application. The XML (xaml) gets translated to javascript components during runtime which will render itself as HTML5 DOM elements. This enables a rapid development of applications.

rAppid.js is currently under rapid development by the authors Tony Findeisen and Marcus Krejpowicz. Visit the [project home](http://rappidjs.com) see the [[Changelog]] and take a look at our [Roadmap](https://trello.com/b/KZIYvyUQ). 

We are looking for collaborators! **Start developing with rAppid.js**. [Follow us](https://twitter.com/rappidjs), [contact us](mailto:support@rappidjs.com) and help us developing rAppid.js - the way we wan't to do it.    

## Table of contents

* [[Installation]]
* Setup a [[Project]] - [project structure](wiki/Project)
* [[XAML]] write your application 
* [Defining classes](Define-and-extend-a-class)
* Define Modules and load them with the [[ModuleLoader]]

## Features 
* Dependency loading (via requirejs)
* Combination of [[XAML]]-Components and HTML5
* [Code behind XML](Code behind)
* Model-View [[Binding]], Two-Way [[Binding]]
* [Virtual / Computed Attributes](Virtual Attributes)
* Dependency [[Injection]]
* [Inline JavaScript](Script) usage in [[XAML]]
* Active Record Pattern for Models
* Single Instance Model Stores
* [Datasources](DataSource) with Processors ([[RestDataSource]] + JSON Processor, XMLProcessor in future)
* Abstract data access layer, which will later supports MongoDb
* [[i18n]]
* [Command Line Interface][CLI]

## Installation
The installation of rAppid.js is simple done via [npm](http://npmjs.org/). For more information see [[Installation]].

```
npm install rAppid.js -d -g
```

## Demos

### Todo-Application

A complex but simple to use Todo application, written to get listed on [http://addyosmani.github.com/todomvc/](http://addyosmani.github.com/todomvc/). See it live at [http://todo.rappidjs.com](http://todo.rappidjs.com).

The source code licensed under MIT can be found at https://github.com/krebbl/rappidjs-todomvc

### Spreadshirt Shop

A simple T-Shirt shop on top of the [Spreadshirt](http://spreadshirt.net) API. See the latest version at [http://shop.rappidjs.com](http://shop.rappidjs.com). To have a look at the source code visit [https://github.com/it-ony/SprdShop](https://github.com/it-ony/SprdShop)


## Setup an rAppid.js application project 
```
rappidjs create app <ApplicationName> [<TargetDirectory>]
```

The ```create``` command will setup the directory structure and install the required modules, so that you can concentrate on developing application. Under the target directory there will be an directory named ```public```. Open the ```index.html``` file in your Browser or even better configurate the public directory as website root in your preferred web-server.

*Note: If you want to test your application without configuring a web-server in a Google Chrome Browser, you have to start Chrome with the follwing parameters ```--disable-web-security```*