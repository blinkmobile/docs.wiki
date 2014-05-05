## JSLint

All new JavaScript work should comply with [JSLint](http://jslint.com/). Also, inspired by the [Google JavaScript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml), we use 2 spaces for indenting and alignment, not tabs.

### JSLint Options

We prefer to set JSLint options at the top of every JavaScript file so that compliance is determined in a uniform manner, regardless of IDEs or text editors used. The typical examples are:

- `/*jslint browser:true, indent:2*/` for front-end JavaScript
- `/*jslint indent:2, node:true*/` for Node.JS

### Undeclared Globals

Globals should be set just beneath the JSLint options, grouped by source and commented as such. For example:

- `/*global suite, test, suiteSetup, suiteTeardown, setup, teardown*/ // Mocha`
- `/*global define, require*/ // Require.JS / AMD`

### Exceptions To JSLint

Whilst this can generally be avoided by improving your approach, sometimes you may need to disable a JSLint warning in order to proceed. Where this is done, a comment should explain why the exception is necessary. For example:

```javascript
/*jslint nomen:true*/ // Node.JS's built-in __dirname and __filename
console.log(__dirname);
/*jslint nomen:false*/
```

## jQuery

JavaScript that makes use of [jQuery](http://jquery.com/) or a jQuery-like API (e.g. Angular.JS) should avoid using features that have been deprecated upstream. In order to detect such cases (and other poor practices), it is recommended that you use [jqlint](https://github.com/jokeyrhyme/jqlint) or automate such testing with [grunt-jqlint](https://github.com/jokeyrhyme/grunt-jqlint).