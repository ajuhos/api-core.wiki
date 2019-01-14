API Core has no support for Swigger on it's own, but using the `api-core-mapper` module, you can provide a `swagger.json` file in a similar manner to providing your API.

First you have to install the module:
```bash
 $ npm install --save api-core-mapper
```

Second you have to extend your code with a new provider:
```javascript
const { ApiSwaggerProvider } = require("api-core-mapper")
const swagger = provider.provide(ApiSwaggerProvider).mapV2()[0]
swagger.info.title = "Test API" //You can set the info object yourself...
```

If you use `express` or `ellipse`, you can do the following to provide your file:
```javascript
app.get('/swagger.json', (req, res) => res.json(swagger))
```
**Important:** Make sure to place this code before providing your API.