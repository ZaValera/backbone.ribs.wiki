Ribs extends Backbone and has the same dependencies:
jQuery, Underscore/Lo-Dash.

To install Ribs include its script tag in your document after all dependencies:

```html
<script src="js/jquery.js"></script>
<script src="js/lodash.js"></script>
<script src="js/backbone.js"></script>
<script src="js/backbone.ribs.js"></script>
```

Ribs supports AMD approach, so you can use Require.js:

```js
require.config({
    paths: {
        jquery: 'js/jquery',
        underscore: 'js/lodash',
        backbone: 'js/backbone',
        ribs: 'js/backbone.ribs'
    }
});
```

### Creating a Model and View:

```js
var RibsView = Backbone.Ribs.View.extend({
    ...
});

var RibsModel = Backbone.Ribs.Model.extend({
    ...
});

var ribsView = new RibsView(),
    ribsModel = new RibsModel();
```