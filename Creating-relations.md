Relations are connections between models, or to be exact, between a model field and a model. So, you need two edges to create a relation (or at least, this is the easy way). 

### 1. Create your second edge ###

A relation needs two edges, so first you have to create a second edge:
```javascript
const { MongooseModelFactory } = require("api-model-mongoose")

module.exports = MongooseModelFactory.createModel("user", "users",
    {
        name: {
            type: String,
            required: true,
            unique: true
        }
    },
    {
        id: "=_id",
        name: "="
    }
)
```

### 2. Update your first edge ###

And you have to update your first edge:
```javascript
const { MongooseModelFactory } = require("api-model-mongoose")

const mongoose = require("mongoose"),
      ObjectId = mongoose.Schema.Types.ObjectId

module.exports = MongooseModelFactory.createModel("entry", "entries",
    {
        name: {
            type: String,
            required: true,
            unique: true
        },
        value: {
            type: String,
            required: true
        },
        owner: {
            type: ObjectId,
            ref: 'user'
        }
    },
    {
        id: "=_id",
        name: "=",
        value: "=",
        owner: "="
    }
)
```

Now every entry has an owner, which is a user entry.

### 3. Create the relation ###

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

In this case we will call the relation `owner`, as we want to access the owner of an entry:
```javascript
module.exports.relationName = "owner"; //The default would be 'user'.
```
On the other side the name will be `entries` by default, which is cool.

And we have to look for the `owner` field to connect with the user entry:
```javascript
module.exports.relationId = "owner";
module.exports.relatedId = "owner";
```

That's it, now you have an API with two edges and one relation. Now you should [provide it for consumption](https://github.com/ajuhos/api-core/wiki/Providing-the-API). 