With Ribs you can add computed model attributes.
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
                    bar: parseInt(val[0]),
                    foo: parseInt(val[1])
                }
            }
        }
    }
});

var compModel = new CompModel();
```
### Get
Independent computed attribute `simpleComp` - computed every time when you get it:
```js
compModel.get('simpleComp'); //"simple"
```
Dependent computed attribute `fooBarComp` - computed, when changed attributes from which it depends:
```js
compModel.get('fooBarComp'); //"10-20"
compModel.set('bar', 50);
```
`"change:bar"` и `"change:fooBarComp"` events will be triggered on the model.
```js
compModel.get('fooBarComp'); //"50-20"
```
### Set
Method `set` must return an hash whose keys are the attributes from which the computed attribute depends.
```js
...
    return {
        bar: parseInt(val[0]),
        foo: parseInt(val[1])
    }
...
```
```js
compModel.set('fooBarComp', '30-70');
```
`"change:bar"`, `"change:foo"` и `"change:fooBarComp"` events will be triggered on the model.
```js
compModel.get('bar'); //30
compModel.get('foo'); //70
```
## Methods
#### addComputeds (computeds)
Add computed attribute to the model:
```js
compModel.addComputeds('simpleComp', function () {
    return 'simple';
});

compModel.addComputeds({
    simpleComp: function () {
        return 'simple';
    },
    newComp: {
        deps: ['bar'],
        get: function (bar) {
            return bar * 10;
        },
        set: function (val) {
            return {
                bar: val / 10
            };
        }
    }
);
```
#### removeComputed (name)
You can remove computed attribute in two ways:

* Call `removeComputed` passing in the name of the computed attribute:  
```js
compModel.removeComputed('fooBarComp');
```
* If computed attribute has a `set` method, you can pass `{unset: true}`:
```js
compModel.set('newComp', 200, {unset: true});
```
#### removeComputeds
Remove all computed attributes from model.
#### toJSON ([options])
If you pass `{computeds: true}` as an option, computed attributes will be included to JSON.

## Notes
1. `set` method is optional.
2. You can pass arguments of any nesting to 'deps', such as `"foo.bar"`.
3. You can pass another computed attributes to 'deps'.
4. If you pass `{silent: true}` to `set` method, all attributes will be updated (native backbone attributes as well as computed attributes), which directly or indirectly (through other computed attributes) are depend on attribute which was modified. 'change' events will not be triggered.