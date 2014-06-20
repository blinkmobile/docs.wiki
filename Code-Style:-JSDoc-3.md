# Code Style: [JSDoc 3](http://usejsdoc.org/)

When documenting JavaScript code, we try to adhere to JSDoc 3.

## [namepaths](http://usejsdoc.org/about-namepaths.html)

When documenting our JavaScript code (or reading our documentation), it is often the case that properties on JavaScript objects will need to be referred to. For example:

```javascript
function MyObject () {
  var innerMember = 'value';
  this.instanceMember = 'value';
}

MyObject.prototype.instanceMember = 'value'; // alternative

MyObject.staticMember = 'value';
```

Valid namepaths from this example include:

- `MyObject#instanceMember` (note the hash)
- `MyObject.staticMember` (note the dot)
- `MyObject~innerMember` (note the tilde)