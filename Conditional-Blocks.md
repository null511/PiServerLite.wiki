Conditional blocks can be used through the '#if' tag. Nesting of multiple conditional blocks is not currently supported, but in progress.

```html
<div class="welcome">
    {{#if isAuthenticated}}
    <span>Hello User!</span>
    {{#else}}
    <a href="#">Log In</a>
    {{#endif}}
</div>
```

Conditions can also be inverted using the `!` operator.

```html
<div class="welcome">
    {{#if !isAuthenticated}}
    <a href="#">Log In</a>
    {{#endif}}
</div>
```
