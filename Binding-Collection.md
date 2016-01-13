Binding collection is useful in cases when you need to create a view for a collection - tables, lists and other structures with multiple similar items.

## Example
```js
var col = new Backbone.Collection([{a: 2}, {a: 6}, {a: 4}]);

var ItemView = Backbone.View.extend({
    initialize: function () {
        this.setElement('<div class="item-view">' + this.model.get('a') + '</div>');
    }
});

var CollectionView = Backbone.Ribs.View.extend({

    bindings: {
        'el': {
            collection: {
                col: 'bindCol',
                view: 'ItemView',
                data: {
                    foo: 'bar'
                }
            }
        }
    },

    ItemView: ItemView,

    initialize: function () {
        this.bindCol= col;
        this.setElement('.bind-col');
    }
});

var colView = new CollectionView();
```

At first look at Binding:
* `el` - selector of element that will be filled with instances of ItemView (see **[Bindings & Processors](/ZaValera/backbone.ribs/wiki/Bindings-&-Processors)**)
* `collection` - binding type (см. **[Bindings & Processors](/ZaValera/backbone.ribs/wiki/Bindings-&-Processors)**)
* `col` - binding attribute that should contain necessary collection
* `bindCol` - collection name used in this binding
* `view` - binding attribute that should contain instance constructor
* `ItemView` - name of the constructor which instances will be created for each model in this collection
* `data` - object that will be passed to `initialize` method for each instance of View along with `model` and `collection`

## Operating procedure of binding
Like all other bindings, it is applyed after the `initialize` method. Therefore, collection and instance constructor `ItemView` should be placed in `this` before applying binding.

During applying binding, for each model in the collection will be created its own instance of ItemView.
The root element of the newly created view will be added inside the element, which selector was described in binding (in this example, `el` - root element of colView).

## waterfallAdding
Normally, when adding a new `view`, they get into the DOM at the same time.
This is done to optimization. But sometimes it is necessary to `view` get into the DOM one after another. For this purpose there is a flag waterfallAdding. It can be used in describing bindings
```js
bindings: {
    'el': {
        collection:{
            col: 'collection',
            view: 'ItemView',
            waterfallAdding: true
        }
    }
}
```
and adding models to collected by `add` method
```js
collection.add([{a: 7}, {a: 8}], {
    waterfallAdding: true
});
```

## Methods
#### addBindings (bindings) (see [addBindings](/ZaValera/backbone.ribs/wiki/Bindings-&-Processors#addbindings-bindings))
This method allows you to apply binding collection as needed. In this case the `data` object can be filled of necessary data.

#### renderCollection ([collection, selector])
* `collection` - collection which was used in binding
* `selector` - element selector

This method updates the interface of the actual state of the collection. Useful if the collection was changed with passing `{silent: true}` or `{sort: false}`.

The same collection can be used in several bindings. If you pass `collection` to the `renderCollection` method, it will be updated bindings only for this collection. If you pass `selector` to the `renderCollection` method, it will be updated only specific binding.

#### getCollectionViews (selector)
This method returns a hash of all `view`, created by binding collection for the item `selector`. The key of this hash is `cid` of model, which is associated with `view`.

## Notes:
* In ItemView `this.model` will refer to a specific model in the collection, and `this.collection` will refer to this collection.
* The root element of the instance ItemView will be added to the DOM after the `initialize` method of this instance is finished.
* The order of the elements in the interface will match the order of the models in the collection. So any changes in the collection (sorting, adding or removing models) will be reflected in the interface.