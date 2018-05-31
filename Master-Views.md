Master Views can be easily defined by placing a `{{#master viewName}}` tag within the child view. Any parent(/master) views should use the `{{$master-content}}` variable for injecting child-view content. This design allows an unlimited number of parent-views to be chained together.

-----
Master.html
```html
<body>
    ...
    {{$master-content}}
    ...
</body>
```

-----
Index.html
```html
{{#master Master.html}}
<div class="jumbotron">
    <h2>Hello World!</h2>
</div>
```