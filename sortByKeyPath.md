```javascript
var list = [
  {
    name : "foo",
    info : {
      favoriteColor : "red",
      age : 5
    }
  },
  {
    name : "bar",
    info : {
      favoriteColor : "green",
      age : 1
    }
  },
  {
    name : "zar",
    info : {
      favoriteColor : "red",
      age : 3
    }
  }
];

_(list).sortByKeyPath("info.favoriteColor");
// --> [{name:"bar", ...}, {name:"zar", ...}, {name:"foo", ...}]
```