Relations are connections between models, or to be exact, between a model field and a model. 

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

### 2. Create the relation ###

```javascript
const { ApiEdgeRelationDescription, ApiEdgeRelationType } = require("api-provider");

module.exports = new ApiEdgeRelationDescription(ApiEdgeRelationType.OneToMany, "user", "entry", true)
module.exports.relationName = "owner";
module.exports.relationId = "owner";
module.exports.relatedId = "owner";
```


 