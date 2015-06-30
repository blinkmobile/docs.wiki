## [Backbone.js](http://backbonejs.com/)

### Views

#### Events hash

```js
{
  'EVENT [data-onEVENT="HANDLER"]': 'HANDLER'
}
```

#### Example

HTML:

```html
<div>
  <button data-onclick="onClick"></button>
</div>
```

JS:

```js
var View = Backbone.View.extend({
  events: {
    'click [data-onclick="onClick"]': 'onClick'
  }
  onClick: function () { /* TODO: */ }
});
```
