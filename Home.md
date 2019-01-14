## Composing APIs ##

You can compose your API from three parts:
 * Edges (with Model Providers)
 * Relations
 * Actions

Then you can make your API available for consumption using Access Providers.

To compose and provide your API, you should use the `api-provider` package:
```javascript
const { ApiProvider } = require('api-provider')
const provider = new ApiProvider(),
      api = provider.version('1.0')

api.edgeDir(`${__dirname}/v1.0/edges`)
   .relationDir(`${__dirname}/v1.0/relations`)
   .actionDir(`${__dirname}/v1.0/actions`))

const { ExpressApiRouter } = require('api-provider-express')
const express = require('express'), 
      app = express()

provider.provide(ExpressApiRouter).apply(app)
app.listen(80)
```

To build your models and edges, you should use a Model Provider (eg. `api-model-mongoose`):
```javascript
const { MongooseModelFactory } = require("api-model-mongoose")

module.exports = MongooseModelFactory.createModel("entry", "entries",
    {
        name: {
            type: String,
            required: true,
            unique: true
        },
        value: String
    }
)
```

Creating relations is mostly done automatically by the model provider, but creating one manually is also easy:
```javascript
const { ApiEdgeRelationDescription, ApiEdgeRelationType } = require("api-provider")
module.exports = new ApiEdgeRelationDescription(
    ApiEdgeRelationType.OneToMany, 
    "user", "entry"
)
```

And actions are also quite cool, we will get there... ;)

## Consuming APIs ##

The API's created with API Core can be consumed using two different methods:
 * [Low-level access](https://github.com/ajuhos/api-core/wiki/Low-level-access): For internal use (eg. Data Access Layer).
 * [High level access](https://github.com/ajuhos/api-core/wiki/High-level-access-(REST-API)): For external use (eg. REST API).
