Binding collection is useful in cases when you need to create a view for a collection - tables, lists and other structures with multiple similar items.

## Example
```js
var col = new Backbone.Collection([{a: 2},{a: 6},{a: 4}]);

var ItemView = Backbone.View.extend({
    initialize: function () {
        this.setElement('<div class="item-view">' + this.model.get('a') + '</div>');
    }
});

var CollectionView = Backbone.Ribs.View.extend({

    bindings: {
        'el': 'collection:{col:bindCol,view:ItemView}'
    },

    ItemView: ItemView,

    initialize: function () {
        this.bindCol= col;
        this.setElement('.bind-col');
    }
});

var colView = new CollectionView();
```

At first look at Binding `'el': 'collection:{col:bindCol,view:ItemView}'`:
* `el` - selector of element that will be filled with instances of ItemView (see **[Bindings & Filters](/ZaValera/backbone.ribs/wiki/Bindings-&-Filters)**)
* `collection` - binding type (см. **[Bindings & Filters](/ZaValera/backbone.ribs/wiki/Bindings-&-Filters)**)
* `col` - binding attribute that should contain necessary collection
* `bindCol` - collection name used in this binding
* `view` - binding attribute that should contain instance constructor
* `ItemView` - name of the constructor which instances will be created for each model in this collection

## Operating procedure of binding
Like all other bindings, it is applyed after the `initialize` method. Therefore, collection and instance constructor should be placed in `this` before applying binding.

During applying binding, for each model in the collection will be created its own instance of ItemView.
The root element of the newly created view will be added inside the element, which selector was described in binding (in this example, `el` - root element of colView).

#### Notes:
* In ItemView `this.model` will refer to a specific model in the collection, and `this.collection` will refer to this collection.
* The root element of the instance ItemView will be added to the DOM after the `initialize` method of this instance is finished.
* The order of the elements in the interface will match the order of the models in the collection. So any changes in the collection (sorting, adding or removing models) will be reflected in the interface.

## Methods
#### applyCollection (selector, collection, View, [data])
This method allows you to apply binding collection as needed. This method has several advantages, before describing binding in `bindings` hash.
* `selector` - selector of element that will be filled with instances of View
* `collection` - collection name used in this binding
* `View` - name of the constructor which instances will be created for each model in this collection
* `data` - object that will be passed to `initialize` method for each instance of View along with `model` and `collection`

```js
colView.applyCollection('.col-bind', col, ItemView, {
    foo: 'bar'
});
```
`applyCollection` returns binding id, which can be used in the `renderCollection` method
#### renderCollection ([bindId])
This method updates the interface of the actual state of the collection. Useful if a collection were conducted manipulation `{silent: true}`.
Этот метод обновляет интерфейс актуальным состоянием коллекции. Useful if the collection was changed with passing `{silent: true}` or `{sort: false}`.

Одна и та же коллекция может быть использована в нескольких биндингах. Если методу передать `bindId`, то будет обновлен только конкретный биндинг.
