API Core provides low level internal access for every edge you define. This interface is independent from the model providers, so for example the interface would be the same for a MongoDB based edge and a MySQL based edge.

### Loading an edge ###
An edge can be loaded by simply requiring it:

```javascript
const edge = require('./edges/myEdge')
```

### Actions ###

The low level interface provides the following actions. Each action has to be called with a context, which specifies the query parameters and returns a promise.

|------------------|-----------------------------------------------------------------------------------|
| Name             | Description                                                                       |
|------------------|-----------------------------------------------------------------------------------|
| getEntry(ctx)    | Returns a single entry of the collection specified by the `id` in the context.    |
| listEntries(ctx) | Returns multiple entries of the collection based on filters in the context.       |
| createEntry(ctx) | Creates a new entry with the data provided in the `body`.                         |
| updateEntry(ctx) | Replaces the entry specified by `id` with the data provided in the `body`.        |
| patchEntry(ctx)  | Edits the entry specified by `id` based on the data provided in the `body`.       |
| removeEntry(ctx) | Removes the entry specified by `id` and returns it.                               |
| exists(ctx)      | Determines whether the entry specified by `id` exists in the collection.          |
|------------------|-----------------------------------------------------------------------------------|

### Action Context ###



### Action Response ###


