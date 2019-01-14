API Core provides low-level internal access for every edge you define. This interface is independent of the model providers, so, for example, the interface would be the same for a MongoDB based edge and a MySQL based edge.

## Using an edge ##
An edge can be loaded by simply requiring it:

```javascript
const edge = require('./edges/myEdge')
edge.getEntry(new ApiEdgeQueryContext("42"))
    .then(resp => console.log(resp.data))
    .catch(err => console.error(`HTTP ${err.status}: ${err.message}`))
```

As this is the low-level internal interface, the public schema mapping won't be applied to results. So, you will receive **raw database responses**.

## Actions ##

The low-level interface provides the following actions. Each action has to be called with a context, which specifies the query parameters and returns a promise.

| Name             | Description                                                                       |
|------------------|-----------------------------------------------------------------------------------|
| getEntry(ctx)    | Returns a single entry of the collection specified by the `id` in the context.    |
| listEntries(ctx) | Returns multiple entries of the collection based on filters in the context.       |
| createEntry(ctx) | Creates a new entry with the data provided in the `body`.                         |
| updateEntry(ctx) | Replaces the entry specified by `id` with the data provided in the `body`.        |
| patchEntry(ctx)  | Edits the entry specified by `id` based on the data provided in the `body`.       |
| removeEntry(ctx) | Removes the entry specified by `id` and returns it.                               |
| exists(ctx)      | Determines whether the entry specified by `id` exists in the collection.          |

### Action Context ###

The context of an action specifies the filters and other parameters which affect the results of the action. 

Mostly you can use the shorthands for configuring the context:

| Name                  | Description                                                                         |
|-----------------------|-------------------------------------------------------------------------------------|
| field(name)           | Adds the specified field to the list of fields present in the response. (By default every field will be present.) |
| paginate(skip, limit) | Skips the specified amount of entries and limits the count of returned entries.     |
| sort(field, ascending)| Adds the specified field with the specified direction to the sorting configuration. |
| populate(name) | Adds the specified field to the list of fields embedded (as an entry) in the response.     |
| filter(field, type, value) | Adds a condition based on the comparison of the specified field with the reference value. |

You can specify the ID using the constructor of the context, or via the `id` property.

Example:
```javascript
const ctx = new ApiEdgeQueryContext("42")
ctx.field("name")
   .field("owner")
   .paginate(10,30)
   .sort("name", true)
   .populate("owner")
   .filter("age", ApiEdgeQueryFilterType.LowerThan, 30)
```

If you need full control, you can specify the following parameters via context:

| Name             | Type      | Description                                                                     |
|------------------|-----------|---------------------------------------------------------------------------------|
| id               | string    | The ID (or key) of the entry to work with, for get, create, update, patch and delete actions. |
| fields           | string[]  | List of the fields to include in the response, if left empty, all fields will be returned by default. |
| populatedFields  | string[]  | List of the fields to populate (embed as an object) in the response.            |
| pagination.skip  | number    | Count of entries to skip before the first returned entry. For paginating lists. |
| pagination.limit | number    | The desired maximum count of entries to return.                                  |
| sortBy           | Sorting[] | Sorts the entries returned by listing. For example: `[ [ "name", 1 ] ]`.          |
| filters          | Filter[]  | The list of filters (where clause) for listing.                                 |

### Action Response ###

Every action provides it's response via a Promise. The response object consists of the following properties:

| Name             | Description                                                                       |
|------------------|-----------------------------------------------------------------------------------|
| metadata         | Meta information related pagination, rate limiting, etc.                          |
| data             | The returned entry or list of entries.                                            |

**Pagination Metadata**: The total count of entries is returned in the metadata as `pagination.total`.

### Action Error ###

When an action fails, the errors mostly are ApiEdgeErrors. These consist of a `status` and a `message` and represent an HTTP status. 
