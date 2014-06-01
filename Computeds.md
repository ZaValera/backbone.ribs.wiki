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