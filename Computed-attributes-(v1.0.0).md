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
Computed attributes computed, when changed attributes on which they depend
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