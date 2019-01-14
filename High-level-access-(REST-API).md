API Core does not provide HTTP REST interface, but it provides high level access to the Query Builder, which makes it easy to integrate it with any web framework or use it with the NodeJS http module.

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

```json
[
  { "id": 1, "name": "Example 1" },
  { "id": 2, "name": "Example 2" }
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
GET /entries?where[name][like]=exam //new RegExp("exam").test(name)
GET /entries?where[age][gt]=20 //age > 20
GET /entries?where[age][gte]=20 //age >= 20
GET /entries?where[age][lt]=20 //age < 20
GET /entries?where[age][lte]=20 //age <= 20
```

## Get a single entry ##
Using the GET verb and the plural form of the edge name followed by the key value for the requested entry, you can get a single entry of the edge:

```
GET /entries/1
```

```json
{ "id": 1, "name": "Example 1" }
```

### Specifying response fields ###

You can specify which fields to include in the response using the `fields` parameter:
```
GET /entries/1?fields=name,value
```

### Population ###

You can populate a related entry using the `embed` parameter:
```
GET /entries/1?embed=owner
```
This entry will be added as an object to the response.

## Create a new entry ##
Using the POST verb and the plural form of the edge name, you can create a single entry of the edge. You have to send the new document in JSON format.

```
POST /entries
{ "name": "Example 3" }
```

The response will be the created entry:

```json
{ "id": 3, "name": "Example 3" }
```

## Replace an entry ##
Using the PUT verb and the plural form of the edge name, you can replace an existing entry. You can append the relevant key to the path or send it inside the body. When using PUT, you **must** send every field of the entry, even unchanged fields.

```
PUT /entries/1
{ "name": "Example 1" }
```
```
PUT /entries
{ "id": 1, "name": "Example 1" }
```

The response will be the new version of the entry:

```json
{ "id": 1, "name": "Example 1" }
```

## Edit (patch) an entry ##
Using the PATCH verb and the plural form of the edge name, you can edit an existing entry. You can append the relevant key to the path or send it inside the body. When using PATCH, you don't have to send all fields of the entry, only those you want to be updated.

```
PATCH /entries/1
{ "name": "Example 1" }
```
```
PATCH /entries
{ "id": 1, "name": "Example 1" }
```

The response will be the new version of the entry:

```json
{ "id": 1, "name": "Example 1" }
```

## Delete an entry ##
Using the DELETE verb and the plural form of the edge name, you can delete an existing entry. You can append the relevant key to the path or send it inside the body.

```
DELETE /entries/1
```
```
DELETE /entries
{ "id": 1, "name": "Example 1" }
```

The response will be the deleted entry:

```json
{ "id": 1, "name": "Example 1" }
```

## Access related entries ##
You can access relations using any verb and execute queries on related fields. For example, you can list the entries of a specific user (whose id is `xyz`) using the GET verb:

```
GET /users/xyz/entries
```

```json
[
  { "id": 1, "name": "Example 1" },
  { "id": 2, "name": "Example 2" }
]
```
