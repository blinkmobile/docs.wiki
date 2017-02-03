## Suggestions

We highly encourage familiarity with [our JavaScript Suggestions](https://github.com/blinkmobile/docs/wiki/Suggestions:-JavaScript).


## Code Style

It is most important for all code in a project to appear as though it were written by the same person, for consistency. In order to facilitate this and avoid needless bike-shedding, there are several ready-to-use code styles that we recommend.

Our preferred style for JavaScript is either [Standard](https://github.com/feross/standard) or [Semi-Standard](https://github.com/Flet/semistandard).

Other alternatives include [Google's JavaScript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml), and [prettier](https://github.com/jlongster/prettier).


## [ESLint](http://eslint.org)

Your JavaScript code should be checked for common mistakes and anti-patterns with [ESLint's recommended rules](http://eslint.org/docs/user-guide/configuring#using-eslintrecommended) at a minimum.

It may also be convenient to use the following plugins / rule-sets as appropriate:

-   [eslint-config-standard](https://github.com/feross/eslint-config-standard) or [eslint-config-semistandard](https://github.com/Flet/eslint-config-semistandard)

-   [eslint-plugin-node](https://github.com/mysticatea/eslint-plugin-node)


### Exceptions

Whilst this can generally be avoided by improving your approach, sometimes you may need to disable an ESLint warning in order to proceed. Where this is done, a comment should explain why the exception is necessary. For example:

```javascript
/* eslint-disable no-console */ // this is a CLI script, so it's really okay to use `console` here
console.warn('oh, no!');
/* eslint-enable no-console */
```