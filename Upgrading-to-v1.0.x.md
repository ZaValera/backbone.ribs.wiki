## What you need to do when upgrading to v1.0.x
1. Update Backbone to version 1.2.0 or above

1. Use only Ribs.Model and Ribs.Collection in bindings

1. Replace the binding `options` to `value`

1. Replace the binding `inDOM` to `toggleByClass`

1. GET RID of computed attributes without `deps`:

 ##### v0.5.x
 ```js
 computeds: {
     simpleComp: function () {
         return 'simple';
     }
 }
 ```
 ##### v1.0.x
 ```js
//A computed attribute must have dependencies
```

1. Rename `filter` to `processor`

 ##### v0.5.x
 ```js
 '.bind-with-processor': {
     text: {
         data: ['model.num1', 'model.num2'],
         filter: function (a, b) {
             return a + b;
         }
     }
 }
 ```
 ##### v1.0.x
 ```js
 '.bind-with-processor': {
     text: {
         data: ['model.num1', 'model.num2'],
         processor: function (a, b) {
             return a + b;
         }
     }
 }
 ```

1. Rename `filters` to `processors`

 ##### v0.5.x
 ```js
 filters: {
     summ: function (a, b) {
         return a + b;
     }
 }
 ```
 ##### v1.0.x
 ```js
 processors: {
     summ: function (a, b) {
         return a + b;
     }
 }
 ```

1. Method `set` of computed attribute must return an array of values instead of a hash:

 ##### v0.5.x
 ```js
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
 ```
 ##### v1.0.x
 ```js
 fooBarComp: {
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
 ```
1. Rename `get` to `set` and vice versa when you describing your own binding type

 **NOTE:** in any Ribs's entities (`computeds`, `handlers`, `processors`) method `set` return value, which will be set to model.
 ##### v0.5.x
 ```js
 handlers: {
     valueCustom: {
         set: function ($el, value) {
             if ($el.val() !== value) {
                 $el.val(value);
             }
         },
         get: function ($el) {
             return parseFloat($el.val());
         }
     }
 }
 ```
 ##### v1.0.x
 ```js
 handlers: {
     valueCustom: {
         get: function ($el, value) {
             if ($el.val() !== value) {
                 $el.val(value);
             }
         },
         set: function ($el) {
             return parseFloat($el.val());
         }
     }
 }
 ```