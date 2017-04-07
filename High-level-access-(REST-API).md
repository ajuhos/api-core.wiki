# High level access (REST API) #

API Core does not provide HTTP REST APIs, but it provides high level access to the query builder, which makes it easy to integrate it with any web framework or use it with the NodeJS http module.

## HTTP Providers ##

Currently the following HTTP providers are available for API Core:
 * Express: [api-provider-express](https://github.com/ajuhos/api-provider-express)
 * Koa: api-provider-koa (coming soon)
 * Restify: api-provder-restify (coming soon)
 * Ellipse: [api-provider-ellipse](https://github.com/ajuhos/api-provider-ellipse)

These first party providers share the same request scheme, which is similar to the scheme used by most APIs.

### List entries ###
Using the GET verb and the plural form of the edge name, you can list all entries of the edge:

*Request*
```
GET /entries
```

*Response*
```
[
  { "name": "Example 1" },
  { "name": "Example 2" },
  ...
]
```

*Specifying response fields*
You can specify which fields to include in the response using the `fields` parameter:
```
GET /entries?fields=name,value
```

*Population*
You can populate a related entry using the `embed` parameter:
```
GET /entries?embed=owner
```
This entry will be added as an object to the response.

*Sorting*
You can sort the  `fields` parameter:
```
GET /entries?sort=-name
```

### Get a single entry ###
Using the GET verb and the plural form of the edge name followed by the key value for the requested entry, you can get a single entry of the edge:

*Request*
```
GET /entries/:id
```

*Response*
```
{ "name": "Example 1" }
```

*Specifying response fields*
You can specify which fields to include in the response using the `fields` parameter:
```
GET /entries/:id?fields=name,value
```

*Population*
You can populate a related entry using the `embed` parameter:
```
GET /entries/:id?embed=owner
```
This entry will be added as an object to the response.

 * GET /students: List entries (eg. )
 * Get an entry (eg. GET /students/3)
 * Create an entry (eg. POST /students)
 * Replace/Update an entry (eg. PUT /students/3)
 * Edit an entry (eg. PATCH /students/3)
 * Remove an entry (eg. DELETE /students/3)
 * Access to operations of one-to-one relations (eg. GET /students/3/class)
 * Access to operations of one-to-many relations (eg. GET /schools/42/students/3/courses)
 * Access to custom operations (eg. PUT /students/3/rename)

Every operation provides standard features like filtering, sorting, population and pagination.