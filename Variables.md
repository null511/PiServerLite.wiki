A standard handlebar syntax is used for variables. Long/nested paths are also supported for public properties and fields.

View Model  
```c#
var vm = new {
    Context = new {
        Message = "Hello World!",
    },
};
```

View  
```html
<span>{{Context.Message}}</span>
```

A few special prefixes have also been defined to manipulate the printed value.

- `&` Performs URL encoding of the value.
- `$` Prevents the value from being HTML encoded.