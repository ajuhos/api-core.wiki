In this example, you will create the entries-user relation from the quick start guide.

You have to inform the API provider about your relations folder:

```javascript
api.relationDir(`${__dirname}/v1.0/relations`)
```

You have to create your relation file in the `relations` directory:
```javascript
const { ApiEdgeRelationDescription, ApiEdgeRelationType } = require("api-provider");

module.exports = new ApiEdgeRelationDescription(
    ApiEdgeRelationType.OneToMany, 
    "user", 
    "entry", 
    true
)
```

The relation description has four parameters:
1. The type of the relation (OneToOne or OneToMany)
2. The singular name of the source model 
3. The singular name of the destination model 
4. Whether the relation is two way (Should we add new operations on both sides?).

After creating your relation, you might have to specify four properties:
* **relationName**: How we should call this relation in a query on the source side?
* **relatedName**: How we should call this relation in a query on the destination side?
* **relationId**: Which field should we look for on the source model when querying from the source side?
* **relatedId**: Which field should we look for on the source model when querying from the destination side?

In this case, we will call the relation `owner`, as we want to access the owner of an entry:
```javascript
module.exports.relationName = "owner"; //The default would be 'user'.
```
On the other side, the name will be `entries` by default, which is cool.

And we have to look for the `owner` field to connect with the user entry:
```javascript
module.exports.relationId = "owner";
module.exports.relatedId = "owner";
```