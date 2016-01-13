Ribs позволяет получать и изменять атрибуты модели на любой глубине.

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
Вы можете использовать любую глубину вложенности:
```js
model.get('foo.deepFoo.deepBar'); //"deepTest"
```
Если имя содержит символ ".", заэкранируйте его с помощью "!":
```js
model.get('foo!.bar'); //"dot"
```
### Set
```js
model.set('foo.bar', 'ribs');
```
`"change:foo.bar"` будет произведен триггер этого события на модели.
```js
model.get('foo.bar'); //"ribs"
```
Вы также можете использовать любую глубину вложенности:
```js
model.set('foo.deepFoo.deepBar', 'deepRibs');
model.get('foo.deepFoo.deepBar'); //"deepRibs"
```
### Propagation
Если в опции методу `set` передать `{propagation: true}`, то произойдет триггер изменения всех атрибутов в цепочке:
```js
model.set('foo.bar', 'ribs');
```
`"change:foo.bar"` и `"change:foo"` будет произведен триггер этих события на модели.

### deepPrevious
Если при создании модели выставить флаг `deepPrevious: true`, то можно получать previous значения любой вложенности.
Но имейте в виду, что эта опция сильно замедляет работу модели.
```js
var Model = Backbone.Ribs.Model.extend({
    deepPrevious: true,
    defaults: {
        foo: {bar: 1}
    }
});

var model = new Model();

model.set('foo.bar', 2);
model.previous('foo.bar'); // 1
```