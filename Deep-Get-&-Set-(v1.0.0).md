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
You may pass `{propagation: true}` as an option to `set` method. Fires a "change" event for all attributes in chain:
```js
model.set('foo.bar', 'ribs');
```
`"change:foo.bar"` и `"change:foo"` events will be triggered on the model.

### deepPrevious
If you create a model with flag `deep Previous: true`, you can get the previous value of any nesting.
But keep in mind that this option make model slower.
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