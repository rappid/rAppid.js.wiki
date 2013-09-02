# Understanding the Concepts of rAppid.js

// TODO

### Think in components

In rAppid.js nearly everything, except of the data is a component. A component can be some service or manager which encapsulates business logic or view which contains view logic for rendering a model.

### Think in Model-View-View-Model bindings

A view should always present the current state of a model. To keep the view always in sync with the model rAppid.js uses bindings. Therfor every view state should be represented by a data model somehow.

### Think in standards

rAppid.js lets you use normal HTML elements and their native attributes combined with bindings. So you don't need to learn a whole new set of attributes. If you know HTML, you can start straight away.  