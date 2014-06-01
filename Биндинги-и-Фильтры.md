```js
var BindingView = Backbone.Ribs.View.extend({
    bindings: {
        'el': 'toggle:model.visible',
        '.bind-text':'text:model.foo',
        '.bind-value':'value:model.bar',
        '.bind-css':'css:{color:model.col,font-weight:model.weight}',
        '.bind-attr':'attr:{data-type:model.type}',
        '.bind-classes':'classes:{bind-classes_active:model.active}',
        '.bind-html':'html:model.template',
        '.bind-disabled':'disabled:model.disabled',
        '.bind-enabled':'enabled:model.enabled',
        '.bind-checked':'checked:model.checkedItems',
        '.bind-with-filter':'text:summ(model.num1,model.num2)'
    },

    filters: {
        summ: function (a, b) {
            return a + b;
        }
    },

    initialize: function () {
        this.setElement('.bind');

        this.model = new Backbone.Ribs.Model({
            visible: true,
            foo: 'foo',
            bar: 123,
            col: 'red',
            weight: 900,
            type: 'someType',
            active: true,
            template: '<div class="bind-template">fooBar</div>',
            disabled: true,
            enabled: true,
            checkedItems: [1, 2, 3],
            num1: 15,
            num2: 13
        });
    }
});

var bindingView = new BindingView();
```
### addBinding
Биндинги можно добавлять позже:
```js
bindingView.addBinding('.new-bind-text', 'text:model.foo');
```
### preventBindings
Механизм применения биндингов запускается после метода `initialize`. Для предотвращения автоматического применения биндингов можно вызвать метод `preventBindings` в теле метода `initialize`.
```js
Backbone.Ribs.View.extend({
    bindings: {
        ...
    },

    initialize: function () {
        this.preventBindings();
    }
});
```
### applyBindings
Чтобы применить биндинги вручную, нужно вызвать метод `applyBindings`.
```js
Backbone.Ribs.View.extend({
    bindings: {
        ...
    },

    initialize: function () {
        this.preventBindings();
    },

    render: function () {
        this.setElement('.bind');
        this.applyBindings();
    }
});
```