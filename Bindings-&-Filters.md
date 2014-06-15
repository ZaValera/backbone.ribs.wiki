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

* Модели, используемые в биндингах, должны быть помещены в `this` до применения биндингов (о применении биндингов см. методы `preventBindings` и `applyBindings`).

* Передавая в биндинги атрибуты модели, можно использовать любую глубину вложенности (см. **[Get и Set вложенных атрибутов модели](/ZaValera/backbone.ribs/wiki/Get-и-Set-вложенных-атрибутов-модели)**).

## Пример кода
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
## Типы биндингов
#### toggle (reed only)
`'el': 'toggle:model.visible'`

Вызывает jQuery метод `toggle`, передавая ему значение атрибута модели.
#### text (reed only)
`'.bind-text':'text:model.foo'`

Вызывает jQuery метод `text`, передавая ему значение атрибута модели.
#### value (reed and  write)
`'.bind-value':'value:model.bar'`

Reed: Вызывает jQuery метод `value`, передавая ему значение атрибута модели.

Write: Вызывает метод `set` модели, передавая ему значение, полученное методом `value`.
#### css (reed only)
`'.bind-css':'css:{color:model.col,font-weight:model.weight}'`

Связывает css-атрибуты элемента с атрибутами модели. Использует jQuery метод `css`.
#### attr (reed only)
`'.bind-attr':'attr:{data-type:model.type}'`

Связывает атрибуты элемента с атрибутами модели. Использует jQuery метод `attr`.
#### classes (reed only)
`'.bind-classes':'classes:{bind-classes_active:model.active}'`

Вызывает jQuery метод `toggleClass`, передавая ему имя класса и значение атрибута модели.
#### html (reed only)
`'.bind-html':'html:model.template'`

Вызывает jQuery метод `html`, передавая ему значение атрибута модели.
#### disabled (reed only)
`'.bind-disabled':'disabled:model.disabled'`

Добавляет элементу атрибут `disabled`, если значение атрибута модели преобразуется в `true`.
#### enabled (reed only)
`'.bind-enabled':'enabled:model.enabled'`

Добавляет элементу атрибут `disabled`, если значение атрибута модели преобразуется в `false`.
#### checked (reed and  write)
`'.bind-checked':'checked:model.checkedItems'`

* Одиночный checkbox

    В этом случае атрибутом модели должна быть булева переменная. Тогда checkbox будет `checked`, если значение атрибута модели равно `true`.
* Группа checkbox-ов

    В этом случае атрибутом модели должен быть массив строк, а каждый checkbox должен иметь атрибут `value`. Тогда `checked` будут те checkbox-ы, `value` которых содержится в этом массиве.
* Radiobutton

    В этом случае атрибутом модели должна быть строка, а каждый radiobutton должен иметь атрибут `value`. Тогда `checked` будет тот radiobutton, `value` которого равно этой строке.

#### mod (reed only)
`'.bind-mod':'mod:{bind-mod_:model.mod}'`

Добавляет элементу css-класс (модификатор), получаемый конкатенацией css-префикса и атрибута модели - `bind-mod_active`.

Если необходимо использовать несколько модификаторов с одинаковым css-префиксом, следует использовать другую форму записи - массив хэшей:

`'.bind-mod':'mod:[{bind-mod_:model.mods.status},{bind-mod_:model.mods.color}]'`
## Фильтры
Фильтры - это функции, которые преобразуют атрибуты модели в нужную форму. В биндинге фильтры записываются в следующем виде:

`'.bind-with-filter':'text:summ(model.num1,model.num2)'`

В данном примере фильтр `summ` принимает два атрибута модели (`num1` и `num2`) и возвращает биндингу `text` их сумму.

Фильтры выполняются в контексте текущего View.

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