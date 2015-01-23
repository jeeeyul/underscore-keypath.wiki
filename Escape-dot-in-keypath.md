Sometimes property name may can contains `.` character.

```javascript
var fixture = {
  "bar.foo" : {
    "zar" : "test",
    "aaa.bbb" : "aaa.bbb"
  }
};
```

## Using double dots
```javascript
_(fixture).valueForKeyPath("bar..foo.zar");  ==> "test"
_(fixture).valueForKeyPath("bar..foo.aaa..bbb");  ==> "aaa.bbb"
```
## Using Brackets
```javascript
_(fixture).valueForKeyPath("['bar.foo']['aaa.bbb']");  ==> "aaa.bbb"
```