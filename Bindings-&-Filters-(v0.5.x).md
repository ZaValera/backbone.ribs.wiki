Bindings allow you to set a one-way or two-way binging between the models and the DOM elements.

* `key` of binding is a selector. If you want to create a binding for the root element, as a selector should use `el`.

* `value` of binding is object of specific format.

***
#### Example:
```js
'.bind-text': {
    text: 'model.foo'
}
```

`.bind-text` - the selector DOM element

`text` - binding type

`model` - the name of the model used in the binding

`foo` - the name of the model attribute
***

#### Notes:

* Models used in bindings should be placed in `this` before applying bindings (see [preventBindings](#preventBindings) and [applyBindings](#applyBindings)).

* Passing the model attributes to the bindings, you can use any depth of nesting (see **[Deep Get & Set](/ZaValera/backbone.ribs/wiki/Deep-Get-&-Set-(v0.5.x))**).

***
#### Example:
```js
var BindingView = Backbone.Ribs.View.extend({
    bindings: {
        'el': {
            toggle: 'model.visible'
        },
        '.bind-dom': {
            inDOM: 'model.isVisible'
        },
        '.bind-text': {
            text: 'model.foo'
        },
        '.bind-value': {
            value: 'model.bar'
        },
        '.bind-css': {
            css: {
                color: 'model.col',
                'font-weight': 'model.weight'
            }
        },
        '.bind-attr': {
            attr: {
                'data-type': 'model.type'
            }
        },
        '.bind-classes': {
            classes: {
                'bind-classes_active': 'model.active'
            }
        },
        '.bind-html': {
            html: 'model.template'
        },
        '.bind-disabled': {
            disabled: 'model.disabled'
        },
        '.bind-enabled': {
            enabled: 'model.enabled'
        },
        '.bind-checked': {
            checked: 'model.checkedItems'
        },
        '.bind-mod': {
            mod: {
                'bind-mod_': 'model.mods.status'
            }
        },
        '.bind-with-filter': {
            text: {
                filter: 'summ',
                data: ['model.num1', 'model.num2']
            }
        },
        '.bind-with-events': {
            value: {
                events: 'keyup change',
                data: 'model.eValue'
            }
        },
        '.bind-with-options': {
            value: {
                data: 'model.complex.foo',
                options: {
                    propagation: true
                }
            }
        }
    },

    handlers = {
        textCustom: function ($el, value) {
            $el.text(value);
        },

        cssCustom: {
            set: function ($el, value, key) {
                $el.css(key, value);
            },
            multiple: true
        },

        valueCustom: {
            set: function ($el, value) {
                if ($el.val() !== value) {
                    $el.val(value);
                }
            },
            get: function ($el) {
                return parseFloat($el.val());
            }
        },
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
            isVisible: false,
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
            num2: 13,
            eValue: 'fooBar',
            complex: {
                foo: 123,
                bar: 321
            }
        });
    }
});

var bindingView = new BindingView();
```
## Bindings types
`read only` - bindings of this type change the DOM-element when the model attribute change.

`read and  write` - bindings of this type create two-way binging between the models and the DOM elements.

`multiple` - bindings of this type can bind multiple parameters simultaneously.
#### <a name="toggle"></a> toggle (read only)
```js
'el': {
    toggle: 'model.visible'
}
```

Uses the jQuery `toggle` method, passing in the value of the model attribute.
#### <a name="indom"></a> inDOM (read only)
```js
'.bind-dom': {
    inDOM: 'model.isVisible'
}
```

Detach the element from DOM, if the value of the model attribute can be converted to `false`.
Instead the element the dummy element is inserted into the DOM:
```html
<div class="ribsDummy" style="display: none;"></div>
```
If binding applied to the root element `el`, then get a link to the item at the DOM, you can use `getEl` method (see [getEl](#getEl)).

By its action this binding is very similar to [toggle](#toggle).This binding has a number of features (see [Notes](#notes)), so if you don't have a compelling reason to use it is recommended to use [toggle](#toggle).
#### text (read only)
```js
'.bind-text': {
    text: 'model.foo'
}
```

Uses the jQuery `text` method, passing in the value of the model attribute.
#### value (read and write)
```js
'.bind-value': {
    value: 'model.bar'
}
```

Read: Uses the jQuery `value` method, passing in the value of the model attribute.

Write: Uses the model `set` method, passing it the value obtained by the `value` method.
#### css (read only, multiple)
```js
'.bind-css': {
    css: {
        color: 'model.col',
        'font-weight': 'model.weight'
    }
}
```

Binds the css-attributes of the element with the attributes of the model. Uses the jQuery `css` method.
#### attr (read only, multiple)
```js
'.bind-attr': {
    attr: {
        'data-type': 'model.type'
    }
}
```

Binds the attributes of the element with the attributes of the model. Uses the jQuery `attr` method.
#### classes (read only, multiple)
```js
'.bind-classes': {
    classes: {
        'bind-classes_active': 'model.active'
    }
}
```

Uses the jQuery `toggleClass` method, passing in the class name and the value of the model attribute.
#### html (read only)
```js
'.bind-html': {
    html: 'model.template'
}
```

Uses the jQuery `html` method, passing in the value of the model attribute.
#### disabled (read only)
```js
'.bind-disabled': {
    disabled: 'model.disabled'
}
```

Adds a `disabled` property to the element, if the value of the model attribute can be converted to `true`.
#### enabled (read only)
```js
'.bind-enabled': {
    enabled: 'model.enabled'
}
```

Adds a `disabled` property to the element, if the value of the model attribute can be converted to `false`.
#### checked (read and write)
```js
'.bind-checked': {
    checked: 'model.checkedItems'
}
```

* Single checkbox

    In this case, the model attribute must be boolean. Checkbox will become `checked`, if the value of the model attribute is equal `true`.
* Group checkboxes

    In this case, the model attribute must be array of string, and each checkbox must have `value` property. Then `checked` will become those checkboxes, which `value` is contained in this array.
* Radiobutton

    In this case, the model attribute must be string, and each radiobutton must have `value` property. Then `checked` will become the radiobutton, which `value` is equal this string.

#### mod (read only, multiple)
```js
'.bind-mod': {
    mod: {
        'bind-mod_': 'model.mods.status'
    }
}
```

Adds a css-class (modifier) to the element, obtained by concatenating css-prefix and the model attribute - `bind-mod_active`.

If you need to use multiple modifiers with the same css-prefix, you should use another form of writing - an array of hashes:

```js
'.bind-mod': {
    mod: [
        {'bind-mod_': 'model.mods.status'},
        {'bind-mod_':'model.mods.color'}
    ]
}
```
## Custom bindings types
If you need, you can add your own types of bindings. They are described in the `handlers` object. Key - the name of a new binding type, value - the object of specific format or `set` function.

```js
handlers = {
    textCustom: function ($el, value) {
        $el.text(value);
    },

    cssCustom: {
        set: function ($el, value, key) {
            $el.css(key, value);
        },
        multiple: true
    },

    valueCustom: {
        set: function ($el, value) {
            if ($el.val() !== value) {
                $el.val(value);
            }
        },
        get: function ($el) {
            return parseFloat($el.val());
        }
    },
}
```
A new binding type can have three fields  - `get`, `set` and `multiple` flag.

`get` - function is called when the DOM-element change. As an argument it receives a DOM-element `$el`. It should return the new value of model attribute.

`set` - function is called when the model attribute change. As an arguments it receives a DOM-element `$el`, new value of model attribute `value` and the name of the linked parameter `key` in the case of multiple binding.

`multiple` - a flag that indicates that the bindings of this type can bind multiple parameters simultaneously.

If the description of the binding type enough `set` function, you can only pass it as a value of binding type. Just as in the case of `textCustom`.

#### Example of multiple binding:
```js
'.bind-custom-css': {
    cssCustom: {
        color: 'model.col',
        'font-weight': 'model.weight'
    }
}
```
In this example several model attributes are associated with several css-properties.

## Events
You can pass events which will update read-write bindings:
```js
'.bind-with-events': {
    value: {
        events: 'keyup change',
        data: 'model.eValue'
    }
}
```
`events` - string in which events are separated by a space.

By default `events === 'change'`.

## Options
You can pass `options` to read-write bindings, which will be passed to the `set` method at changing model attribute:
```js
'.bind-with-options': {
    value: {
        data: 'model.complex.foo',
        options: {
            propagation: true
        }
    }
}
```
## Filters
Filters are functions that convert model attributes in the required form.
```js
filters: {
    multi: {
        get: function (val) {
            return val + '';
        },
        set: function (val) {
            return parseInt(val, 10);
        }
    },
    simple: function (a, b) {
        return a + b;
    }
}
```

The filter consists of the `set` and` get` functions.
The `get` function takes the value of the model attribute and returns a value that will be passed to binding. The `set` function takes the value of the element (it depends on the type of binding), and returns the value that will be set to the model attribute.

In most cases, only the `get` function is needed. In this case, the filter can be written in simplified form as filter `simple`.

Filters can be described in the object `filters`, either directly in the bindings.
Filter must be written in the following form:
```js
//filter described in binding
'.bind-with-filter': {
    text: {
        filter: function (a, b) {
            return a + b;
        },
        data: ['model.num1', 'model.num2']
    }
}
```

or

```js
//filter described in "filters"
'.bind-with-filter': {
    text: {
        filter: 'simple',
        data: ['model.num1', 'model.num2']
    }
}
```

In this example, the `simple` filter receives two model attributes (`num1` and `num2`) and returns their sum to the `text` binding.

Filters are invoked in context of the current View.

Each View can define its own set of filters, but there are also the default filters (their set will be enlarged):

#### not
```js
'.bind-with-not-filter': {
    toggle: {
        filter: 'not',
        data: 'model.active'
    }
}
```

Inverts the value of the model argument passed to it.
#### length
```js
'.bind-with-length-filter': {
    text: {
        filter: 'length',
        data: 'model.checkedItems'
    }
}
```

Returns `length` property, if the model attribute has it. Otherwise, it returns `0`.

## Methods
#### <a name="getEl"></a> getEl
Returns a reference to the jQuery object of the root element of view. Use this method when binding [inDOM](#indom) is applied to the root element. In this case, the method returns the element that location in DOM - the root element or dummy element.

#### appendTo (selector)
Append root element to the end of passed element. Recommended when Binding [inDOM](#indom) is applied to the root element.

#### addBindings (bindings)
`addBindings` method allows you to add bindings as needed:
```js
bindingView.addBindings({
    'el': {
        text: 'model.foo',
        toggle: 'model.visible'
    },
    '.new-bind-text': {
        text: 'model.foo'
    }
});

bindingView.addBindings('.new-bind-text', {
    text: 'model.foo'
});
```
You can pass hash of bindings or you can pass selector as first argument and binding as second argument.

#### <a name="preventBindings"></a> preventBindings
The applying binding mechanism runs after `initialize` method. To prevent automatic applying bindings you can call `preventBindings` method in `initialize`.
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
To apply the bindings manually (if was called [preventBindings](#preventBindings) method), should call `applyBindings` method.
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

#### <a name="removeBindings"></a> removeBindings ([selector, bindingName])
This method removes all bindings applied earlier.
```js
view.removeBindings(); //removing all bindings
```
```js
view.removeBindings('.bind'); //removing all bindings of '.bind' element
```
```js
view.removeBindings('.bind', 'text'); //removing 'text' binding of '.bind' element
```
```js
view.removeBindings('.bind', ['text', 'classes']); //removing 'text' and 'classes' bindings of '.bind' element
```
```js
view.removeBindings({
    '.bind': 'all',                   // removing all bindings of '.bind' element
    '.class-bind': 'classes',         // removing 'classes' binding of '.class-bind' element
    '.text-bind': ['classes', 'text'] // removing 'text' and 'classes' bindings of '.text-bind' element
});
```

#### updateBindings
Updates bindings with actual data. Useful if `{silent: true}` was passed as an option to `set` method or new DOM elements have been added.

Use of method is identical method [removeBindings](#removeBindings).

## <a name="notes"></a> Notes
1. It is not recommended to use `all` as name of binding type (see [removeBindings](#removeBindings)).
2. When removing [inDOM](#indom) binding element will be returned into DOM independent on the value of the model attribute.
3. When you apply [inDOM](#indom) binding to the view root element, be careful. Depending on the value of the model attribute, the root element may be out of DOM. Therefore, recommended to use method [getEl](#getEl) for any manipulation of the element relative to DOM. In this case you are guaranteed to get the element at the DOM. If it is necessary to manipulate directly by the element itself, it is available as `view.$el`.
3. If you add a new binding with the same selector and binding type, old binding will be removed at first.