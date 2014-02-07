Plucks and returns an array with given key path.

#### _.pluckByKeyPath(list, keyPath)
* list : a collection
* keyPath : keyPath to pluck

```javascript
var list = [
  {
    foo : {
      bar : "first"
    }
  },
  {
    foo : {
      bar : "second"
    }
  }
];

_(list).pluckByKeyPath("foo.bar"); // --> ["first", "second"]
```