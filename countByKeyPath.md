#### countByKeyPath(array, keyPath)
* array
* keypath

#### example
```javascript
var list = [
  {
    name : "foo",
    info : {
      favoriteColor : "red"
    }
  },
  {
    name : "bar",
    info : {
      favoriteColor : "green"
    }
  },
  {
    name : "zar",
    info : {
      favoriteColor : "red"
    }
  }
];

_(list).countByKeyPath("info.favoriteColor");
// --> {"red" : 2, "green" : 1}
```