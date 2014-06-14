Ribs allow to get and set model attributes on any depth.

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
You can use any depth of nesting:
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
`"change:foo.bar"` event will be triggered on the model.
```js
model.get('foo.bar'); //"ribs"
```
You also can use any depth of nesting:
```js
model.set('foo.deepFoo.deepBar', 'deepRibs');
model.get('foo.deepFoo.deepBar'); //"deepRibs"
```
### Propagation
You may pass `{propagation: true}` as an option to `set` method and will be triggered
Если в опции методу `set` передать `{propagation: true}`, то произойдет триггер изменения всех атрибутов в цепочке:
```js
model.set('foo.bar', 'ribs');
```
`"change:foo.bar"` и `"change:foo"` events will be triggered on the model.