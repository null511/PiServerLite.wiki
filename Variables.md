A standard handlebar syntax is used for variables.

View Model  
```c#
var vm = new {
    message = "Hello World!";
};
```

View  
```html
<span>{{message}}</span>
```

A few special prefixes have also been defined to manipulate the printed value.

- `&` Performs URL encoding of the value.