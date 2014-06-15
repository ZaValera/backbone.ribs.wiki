Bindings allow you to set a one-way or two-way binging between the models and the DOM elements.

* `key` of binding is a selector. If you want to create a binding for the root element, as a selector should use `el`.

* `value` of binding is a json-similar string.

***
#### Example:
`'.bind-text':'text:model.foo'`

`.bind-text` - the selector DOM element

`text` - binding type

`model` - the name of the model used in the binding

`foo` - the name of the model attribute
***

#### Notes:

* Models used in bindings should be placed in `this` before applying bindings (see `preventBindings` and `applyBindings`).

* Passing the model attributes to the bindings, you can use any depth of nesting (see **[Deep Get & Set](/ZaValera/backbone.ribs/wiki/Deep-Get-&-Set)**).

## Example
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
        '.bind-mod':'mod:{bind-mod_:model.mods.status}',
        '.bind-with-filter':'text:sum(model.num1,model.num2)'
    },

    filters: {
        sum: function (a, b) {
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
            mods: {
                color: 'green'
                status: 'active'
            },
            num1: 15,
            num2: 13
        });
    }
});

var bindingView = new BindingView();
```
## Bindings types
#### toggle (reed only)
`'el': 'toggle:model.visible'`

Uses the jQuery `toggle` method, passing in the value of the model attribute.
#### text (reed only)
`'.bind-text':'text:model.foo'`

Uses the jQuery `text` method, passing in the value of the model attribute.
#### value (reed and  write)
`'.bind-value':'value:model.bar'`

Reed: Uses the jQuery `value` method, passing in the value of the model attribute.

Write: Uses the model `set` method, passing it the value obtained by the `value` method.
#### css (reed only)
`'.bind-css':'css:{color:model.col,font-weight:model.weight}'`

Binds the css-attributes of the element with the attributes of the model. Uses the jQuery `css` method.
#### attr (reed only)
`'.bind-attr':'attr:{data-type:model.type}'`

Binds the attributes of the element with the attributes of the model. Uses the jQuery `attr` method.
#### classes (reed only)
`'.bind-classes':'classes:{bind-classes_active:model.active}'`

Uses the jQuery `toggleClass` method, passing in the class name and the value of the model attribute.
#### html (reed only)
`'.bind-html':'html:model.template'`

Uses the jQuery `html` method, passing in the value of the model attribute.
#### disabled (reed only)
`'.bind-disabled':'disabled:model.disabled'`

Adds a `disabled` property to the element, if the value of the model attribute can be converted to `true`.
#### enabled (reed only)
`'.bind-enabled':'enabled:model.enabled'`

Adds a `disabled` property to the element, if the value of the model attribute can be converted to `false`.
#### checked (reed and  write)
`'.bind-checked':'checked:model.checkedItems'`

* Single checkbox

    In this case, the model attribute must be boolean. Checkbox will become `checked`, if the value of the model attribute is equal `true`.
* Group checkboxes

    In this case, the model attribute must be array of string, and each checkbox must have `value` property. Then `checked` will become those checkboxes, which `value` is contained in this array.
* Radiobutton

    In this case, the model attribute must be string, and each radiobutton must have `value` property. Then `checked` will become the radiobutton, which `value` is equal this string.

#### mod (reed only)
`'.bind-mod':'mod:{bind-mod_:model.mod}'`

Adds a css-class (modifier) to the element, obtained by concatenating css-prefix and the model attribute - `bind-mod_active`.

If you need to use multiple modifiers with the same css-prefix, you should use another form of writing - an array of hashes:

`'.bind-mod':'mod:[{bind-mod_:model.mods.status},{bind-mod_:model.mods.color}]'`
## Filters
Filters are functions that convert model attributes in the required form. Filter must be written in the following form:

`'.bind-with-filter':'text:sum(model.num1,model.num2)'`

In this example, the `sum` filter receives two model attributes (`num1` and `num2`) and returns their sum to the `text` binding.

Filters are invoked in context of the current View.

Каждое View может определить свой набор фильтров, но также существуют фильтры по умолчанию (их набор будет пополняться):

#### not

`'.bind-with-not-filter':'toggle:not(model.active)'`

Инвертирует переданное ему значение аргумента модели.
#### length

`'.bind-with-length-filter':'text:length(model.checkedItems)'`

Возвращает свойство `length`, если атрибут модели имеет его. В противном случае возвращает `0`.

## Методы
#### addBinding (selector, bindings)
Метод `addBinding` позволяет добавлять биндинги по мере необходимости:
```js
bindingView.addBinding('.new-bind-text', 'text:model.foo');
```
Первым аргументом передается селектор, вторым - строка биндинга.
#### preventBindings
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
#### applyBindings
Чтобы применить биндинги вручную (если до этого был вызван метод `preventBindings`), нужно вызвать метод `applyBindings`.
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
#### removeBindings

Этот метод удаляет все биндинги, примененные до этого.

#### updateBindings

Обновляет все биндинги актуальными данными. Полезен, если был `set` с `{silent: true}` или в DOM были добавлены новые элементы.