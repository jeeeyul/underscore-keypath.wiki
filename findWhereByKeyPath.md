Just same as whereByKeypath but it returns only first matching element not an array.

#### findWhereByKeyPath(list, query)
* list : a collection to lookup
* query : key-value JSON Object to find.

```javascript
var list = [
  {
    name : "foo",
    age : 1,
    company : {
      name : "nodejs"
    }
  },
  {
    name : "bar",
    age : 2,
    company : {
      name : "nodejs"
    }
  },
  {
    name : "zar",
    age : 3,
    company : {
      name : "nodejs"
    }
  }
];

_(list).whereByKeyPath({"company.name" : "nodejs"});
// --> {name:"foo",...}
```