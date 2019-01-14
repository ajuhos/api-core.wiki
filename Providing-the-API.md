You can access an API:
* by using the [low level interface](https://github.com/ajuhos/api-core/wiki/Low-level-access) of the edges
* by creating API queries
* via access providers

### 1. Choosing your way ###

For now will stick to access providers. Similar to model providers, these hide the implementation details and provide you a simple way to connect with an existing framework. While we support multiple web frameworks, for now we will use `express` and the `api-provider-express` module:
```bash
 $ npm install --save express api-provider-express body-parser
```

### 2. Providing your API ###

To provide your API you have to extend your base code, which looks like the following:
```javascript
//1. Creating the API
const { ApiProvider } = require('api-provider')
const provider = new ApiProvider(),
      api = provider.version('1.0')

//2. Composing the API
api.edgeDir(`${__dirname}/v1.0/edges`)
```

You have to add the third and fourth steps:
```javascript
//3. Setting up Mongoose and Express
const mongoose = require("mongoose")
mongoose.Promise = global.Promise
mongoose.connect('mongodb://localhost/test')

const express = require('express'),
      app = express()
app.use(require('body-parser').json())

//4. Providing the API
const { ExpressApiRouter } = require('api-provider-express')
provider.provide(ExpressApiRouter)
        .apply(app)

app.listen(80, () => console.log('Listening on port 80...'))
```

### 3. Starting your API ###

Now you are ready to start your API (if you've created the `package.json` file):
```bash
 $ npm start
```

_For this demo to work, you will need a local installation of MongoDB and sudo / administrator access during execution._

Congratulations, you are all set. Let's [consume the API](https://github.com/ajuhos/api-core/wiki/Consuming-the-API)!