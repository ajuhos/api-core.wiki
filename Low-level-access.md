API Core provides low level internal access for every edge you define. This interface is independent from the model providers, so for example the interface would be the same for a MongoDB based edge and a MySQL based edge.

### Loading an edge ###
An edge can be loaded by simply requiring it:

```javascript
const edge = require('./edges/myEdge')
```

### Actions ###

|Name|Description|
|----|-----------|
|getEntry(ctx)||
|listEntries(ctx)||
|createEntry(ctx)||
|updateEntry(ctx)||
|patchEntry(ctx)||
|deleteEntry(ctx)||
