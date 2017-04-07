API Core does not provide HTTP REST interface, but it provides high level access to the Query Builder, which makes it easy to integrate it with any web framework or use it with the NodeJS http module.

# HTTP Providers #

Currently the following HTTP providers are available for API Core:
 * Express: [api-provider-express](https://github.com/ajuhos/api-provider-express)
 * Koa: api-provider-koa (coming soon)
 * Restify: api-provder-restify (coming soon)
 * Ellipse: [api-provider-ellipse](https://github.com/ajuhos/api-provider-ellipse)

These first-party providers share the same request scheme, which is similar to the scheme used by most APIs.

## List entries ##
Using the GET verb and the plural form of the edge name, you can list all entries of the edge:

```
GET /entries
```

```
[
  { "name": "Example 1" },
  { "name": "Example 2" },
  ...
]
```

### Specifying response fields ###

You can specify which fields to include in the response using the `fields` parameter:
```
GET /entries?fields=name,value
```

### Population ###

You can populate a related entry using the `embed` parameter:
```
GET /entries?embed=owner
```
This entry will be added as an object to the response.

### Sorting ###

You can sort the resulting array using the `sort` parameter:
```
GET /entries?sort=-name
```

### Pagination ###

To paginate you have to specify the page size by setting the `limit` property to the desired maximum count of entries on a page.

You can request a specific page by providing how many entries to skip (so this example will return entries 3...13):
```
GET /entries?limit=10&skip=2
```

Or you can request a specific page by providing the page id (so this example will return entries 11...21):
```
GET /entries?limit=10&page=2
```

### Advanced queries ###

You can filter the results based on specific field values using the standard comparison operators:
```
GET /entries?name=example //name == "example"
GET /entries?where[name][eq]=example //name == "example"
GET /entries?where[name][ne]=example //name != "example"
GET /entries?where[age][gt]=20 //age > 20
GET /entries?where[age][gte]=20 //age >= 20
GET /entries?where[age][lt]=20 //age < 20
GET /entries?where[age][lte]=20 //age <= 20
```

## Get a single entry ##
Using the GET verb and the plural form of the edge name followed by the key value for the requested entry, you can get a single entry of the edge:

```
GET /entries/:id
```

```
{ "name": "Example 1" }
```

### Specifying response fields ###

You can specify which fields to include in the response using the `fields` parameter:
```
GET /entries/:id?fields=name,value
```

### Population ###

You can populate a related entry using the `embed` parameter:
```
GET /entries/:id?embed=owner
```
This entry will be added as an object to the response.