After [creating the API](https://github.com/ajuhos/api-core/wiki/Creating-the-API), you can continue with creating your first edge.

An API Edge consists of a data model for a specific model provider and a collection of operations. There are default operations available on every edge, which you can customise, and you can create also create your own operations. 

The default operations are the following:
* **Get an entry**: Returns an entry from the data provider which has the specified ID.
* **List entries**: Returns a list of entries from the data provider based on the specified filters.
* **Create an entry**: Creates a new entry in the data provider based on the specified model data.
* **Replace an entry**: Replaces an existing entry in the data provider which has the specified ID based on the specified model data.
* **Edit an entry**: Updates an existing entry in the data provider which has the specified ID based on the specified model data.
* **Remove an entry**: Removes an existing entry from the data provider which has the specified ID.

Models with relations have additional default operations, whose will be described in the next chapter.

### 1. Choosing your provider ###

An API can be built from data models for multiple data providers. So you have to specify the data provider for each API Edge you build. This can be done by implementing the API Edge Definition interface. You can implement it yourself for your own data source, but most times you can use an existing implementation, called a model provider.

This time you will use the Mongoose Model Provider, which allows you to create API Edges for MongoDB collections:
```bash
 $ npm install --save api-model-mongoose
```

### 2. Creating your edge ###

