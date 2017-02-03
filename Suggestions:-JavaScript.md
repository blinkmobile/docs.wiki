# Suggestions: JavaScript


## Maintainability, Sustainability

-   Write code in [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode) by having `'use strict'` at the top of your script file

    -   Note that code `import`ed in ES2015 is always interpreted as strict-mode

-   Extract shared logic out into separate files, and use a module system so that you can `require()` as needed

-   Keep credentials and other environment variables out of your code. See [dotenv](https://github.com/motdotla/dotenv) or similar approaches

-   Consider keeping integration functions (e.g. network requests, libraries) separate from processing functions (e.g. transformations, data traversal) in order to make them easier to test

-   Consider writing automated tests with one of the following test frameworks or similar: [ava](https://github.com/avajs/ava), [jest](https://github.com/facebook/jest), [mocha](https://github.com/mochajs/mocha), [tape](https://github.com/substack/tape)

-   Lint your code for common mistakes and anti-patterns by using [ESLint](http://eslint.org) with its [recommended rules](http://eslint.org/docs/user-guide/configuring#using-eslintrecommended) at a minimum


## Convenient HTTP Requests

Here are our favourite ways of making HTTP requests with JavaScript:

-   browser: [`fetch()`](https://developer.mozilla.org/en/docs/Web/API/Fetch_API) (built-in)

-   Node.js: [node-fetch](https://github.com/bitinn/node-fetch) (like browsers' `fetch()`)

-   both (isomorphic): [got](https://github.com/sindresorhus/got), [request](https://github.com/request/request)



## Front-End

-   use hash-based routing in Cordova / webview apps, and [consider using hash-based routing for web apps, too](http://jamesknelson.com/push-state-vs-hash-based-routing-with-react-js/)


## See Also

-   [Node.js best practices from RisingStack](https://blog.risingstack.com/node-js-best-practices/)

-   [Node.js best practices from Heroku](https://devcenter.heroku.com/articles/node-best-practices)

-   [awesome list of JavaScript resources](https://github.com/sorrycc/awesome-javascript)

-   [awesome list of awesome lists](https://github.com/sindresorhus/awesome)