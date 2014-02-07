Just same as whereByKeypath but it returns only first matching element not an array.
```javascript
_(list).whereByKeyPath({"company.name" : "nodejs"});
// --> {name:"foo",...}
```