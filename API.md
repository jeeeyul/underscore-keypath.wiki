## valueForKeyPath(obj, keyPath, fallbackValue)
Returns value for given key path("." separated property names)

* obj : An object to get value of property.
* keyPath : "." separated property path. 
* fallbackValue : fallback value which will be retuned when there is no matching value for given key path.

```javascript
var obj = {
  foo : {
    bar : "test"
  }
};

_(obj).valueForKeyPath("foo.bar"); // --> "test"
_(obj).valueForKeyPath("foo.notExistingProperty", "fallback"); // --> "fallback"
```
#### Getter method
What if there is a getter for given keypath, **underscore-keypath** tries to use it.
```javascript
var bar = {
  _name : "Hello",
  _valid : true
};

bar.getName = function(){
  return this._name;
};

bar.isValid = function(){
  return this._valid;
}

_(bar).valueForKeyPath("name"); // --> "Hello"
_(bar).valueForKeyPath("valid"); // --> true

var foo = {
  "bar" : bar
};

_(foo).valueForKeyPath("bar.name") // --> Hello
//                      ^^^ 
//                        will be passed as "this" to getter
```
#### Access Array
You can access elements in array with number:
```javascript
var obj = {
  data : ["foo", "bar"]
};

_(obj).valueForKeyPath("data.0"); // --> "foo"
```
What if current context is an instance of Array, You can use element selector(starts with "@") on your key path.
* @first : first element
* @last : last element
* @max : max value element
* @min : min value element
* @size : size of array

```javascript
var elements = [
  {
     data : [1, 2, 3, 4, 5]
  },
  {
     data : [10, 20, 30, 40, 50]
  }
]

_(elements).valueForKeyPath("@first.@size"); // --> 5
_(elements).valueForKeyPath("@last.@max"); // --> 50
```

> These element selectors are read-only for now.

## setValueForKeyPath(obj, keyPath, newValue)
Do you really need description for this function? Really?

## pluckByKeyPath(list, keyPath)
Plucks and returns an array with given key path.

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

## whereByKeyPath(list, query)
Returns a array which contains elements which are matched with given query(key-value json) object.
* list : collection to query.
* query : filter that composed with key and expected value.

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
// --> [{name:"foo",...}, {name:"bar", ...}]
```


## findWhereByKeyPath(list, query)
Just same as whereByKeypath but it returns only first matching element not an array.
```javascript
_(list).whereByKeyPath({"company.name" : "nodejs"});
// --> {name:"foo",...}
```