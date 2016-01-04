With Ribs you can add computed model attributes.
```js
var CompModel = Backbone.Ribs.Model.extend({
    defaults: {
        ribs: 10
        bar: 20,
        foo: 30
    },

    computeds: {
        simpleComp: {
            deps: 'ribs',
            get: function (ribs) {
                return ribs + '';
            },
            toJSON: true
        },
        singleComp: {
            deps: 'ribs',
            get: function (ribs) {
                return ribs * 10;
            },
            set: function (val) {
                return val / 10;
            }
        },
        multiComp: {
            deps: ['bar', 'foo'],
            get: function (bar, foo) {
                return bar + '-' + foo;
            },
            set: function (val) {
                var vals = val.split('-'),
                    bar = parseInt(vals[0]),
                    foo = parseInt(vals[1]);

                return [bar, foo];
            }
        }
    }
});

var compModel = new CompModel();
```
### Get
Computed attributes computed, when changed attributes on which they depend:
```js
compModel.get('simpleComp'); //"10"
compModel.get('singleComp'); //100
compModel.get('multiComp'); //"20-30"
compModel.set('bar', 50);
```
`"change:bar"` и `"change:multiComp"` events will be triggered on the model.
```js
compModel.get('multiComp'); //"50-30"
```
### Set
Method `set` must return values of attributes from which the computed attribute depends. If a computed attribute is dependent on single attribute (singleComp), the `set` method must return the single value. If a computed attribute depends on several attributes (multiComp), the set method must return an array of values in the same order that they were listed in `deps`.
```js
compModel.set('multiComp', '30-70');
```
`"change:bar"`, `"change:foo"` and `"change:multiComp"` events will be triggered on the model.
```js
compModel.get('bar'); //30
compModel.get('foo'); //70
```
## Methods
#### isComputed (name)
Check whether the attribute is computed:
```js
compModel.isComputed('foo'); //false
compModel.isComputed('simpleComp'); //true
```
#### addComputeds (computeds)
Add computed attribute to the model:
```js
compModel.addComputeds('newSimpleComp', {
    deps: 'ribs',
    get: function (ribs) {
        return ribs + '';
    }
});

compModel.addComputeds({
    newSingleComp: {
        deps: 'bar',
        get: function (bar) {
            return bar * 10;
        },
        set: function (val) {
            return val / 10;
        }
    },
    newMultiComp: {
        deps: ['bar', 'foo'],
        get: function (bar, foo) {
            return bar + '-' + foo;
        }
    }
});
```
#### removeComputeds (names)
Remove computed attributes by passing their names:
```js
compModel.removeComputeds('newSimpleComp'); //removing a single computed attribute
compModel.removeComputeds(['newSingleComp', 'newMultiComp']); //removing several computed attributes
ompModel.removeComputeds(); //removing all computed attributes
```
#### toJSON ([options])
If you pass `{computeds: true}` as an option, computed attributes will be included to JSON.

If the computed attribute has a flag `toJSON: true`, this attribute will be included to JSON.

If you pass `{computeds: true}` as an option, no one computed attribute will be included to JSON.

## Notes
1. `set` method is optional.
2. You can pass arguments of any nesting to 'deps', such as `"foo.bar"`.
3. You can pass another computed attributes to 'deps'.
4. If you pass `{silent: true}` to `set` method, all attributes will be updated (native backbone attributes as well as computed attributes), which directly or indirectly (through other computed attributes) are depend on attribute which was modified. 'change' events will not be triggered.