## Extensions for Object
### valueForKeyPath(obj, keyPath, fallbackValue)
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
#### getter
What if there is a getter for given keypath, **underscore-keypath** tries to use it.
```javascript
var obj = {
  foo : {
    _name : "Hello",
    _valid : true,
    
    getName : function(){
      return this._name;
    },
    
    isValid : function(){
      return this._valid;
    }
  }
};

_(obj).valueForKeyPath("foo.name"); // --> "Hello"
_(obj).valueForKeyPath("foo.valid"); // --> true
```

#### Array
```javascript

var obj = {
  data : ["foo", "bar"]
};

_(obj).valueForKeyPath("data.0"); // --> "foo"

#### @property
What if current context is an instance of Array, You can use element selector on your key path.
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

### setValueForKeyPath(obj, keyPath, newValue)
Do you really need description for this function? Really?

## Extensions for collection
### pluckByKeyPath(list, keyPath)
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

### whereByKeyPath(list, query)
### findWhereByKeyPath(list, query)