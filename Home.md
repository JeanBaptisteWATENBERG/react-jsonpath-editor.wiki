Welcome to the react-jsonpath-editor wiki!

Mongo expolorations

```js
const parse = require('mongodb-language-model').parse;

const query = {"name": "foo.pdf", "extendedProperties.status": {"$in": ["TEST1", "TEST2"]}, "$or": [{"data.objects.field": "value1", "size": {"$gt": 3}}, {"size": {"$lte": 3}}]};

const queryAst = parse(JSON.stringify(query));
console.log(query)
console.log(JSON.stringify(queryAst, null, 2))
```