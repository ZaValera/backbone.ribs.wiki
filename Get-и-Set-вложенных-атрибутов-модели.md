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