Ribs extends Backbone and has the same dependencies:
jQuery, Underscore/Lo-Dash.

Backbone version must be 1.2.0 or higher.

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

### Creating a Model, Collection and View:

```js
var RibsModel = Backbone.Ribs.Model.extend({
    ...
});

var RibsCollection = Backbone.Ribs.Collection.extend({
    ...
});

var RibsView = Backbone.Ribs.View.extend({
    ...
});

var ribsModel = new RibsModel(),
    ribsCollection = new RibsCollection()
    ribsView = new RibsView();
```