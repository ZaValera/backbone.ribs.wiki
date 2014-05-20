## Deep Get/Set

```js
var model = new Backbone.Ribs.Model({
    foo: {
        bar: 'test',
        deepFoo: {
            deepBar: 'deepTest'
        }
    },
    'foo.bar': 'dot'
});
```
### Get
```js
model.get('foo.bar'); //"test"
```
You can use any depth:
```js
model.get('foo.deepFoo.deepBar'); //"deepTest"
```
If the name contains "." escape it by "!":
```js
model.get('foo!.bar'); //"dot"
```
### Set
```js
model.set('foo.bar', 'ribs');
```
`"change:foo.bar"` event will be triggered on the model
```js
model.get('foo.bar'); //"ribs"
```
You can also use any depth:
```js
model.set('foo.deepFoo.deepBar', 'deepRibs');
model.get('foo.deepFoo.deepBar'); //"deepRibs"
```
## Computeds
Вычисляемые поля модели.
```js
var CompModel = Backbone.Ribs.Model.extend({
    defaults: {
        bar: 10,
        foo: 20
    },

    computeds: {
        simpleComp: function () {
            return 'simple';
        },
        fooBarComp: {
            deps: ['bar', 'foo'],
            get: function (bar, foo) {
                return bar + '-' + foo;
            },
            set: function (val) {
                val = val.split('-');

                return {
                    bar:  parseInt(val[0]),
                    foo: parseInt(val[1])
                }
            }
        }
    }
});

var compModel = new CompModel();
```
### Get
Независимое вычисляемое поле `simpleComp` вычисляется каждый раз при его чтении:
```js
compModel.get('simpleComp'); //"simple"
```
Зависимое вычисляемое поле `fooBarComp` пересчитывается при изменении полей, от которых оно зависит:
```js
compModel.get('fooBarComp'); //"10-20"
compModel.set('bar', 50);
```
`"change:bar"` и `"change:fooBarComp"` произойдет триггер этих событий на модели
```js
compModel.get('fooBarComp'); //"50-20"
```
### Set
Метод `set` должен возвращать объект, ключами которого являются поля модели, от которых зависит вычисляемое поле.
```js
...
    return {
        bar:  parseInt(val[0]),
        foo: parseInt(val[1])
    }
...
```
```js
compModel.set('fooBarComp', '30-70');
```
`"change:bar"`, `"change:foo"` и `"change:fooBarComp"` произойдет триггер этих событий на модели
```js
compModel.get('bar'); //30
compModel.get('foo'); //70
```
## Bindings & Filters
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