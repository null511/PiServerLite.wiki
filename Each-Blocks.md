In the following example, `Collection` is a `List<T>` of dynamic objects on the view-model. The enumerated values returned are available within the block as keys prefixed with `item`.

```html
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
        </tr>
    </thead>
    <tbody>
        {{#each Collection.item}}
        <tr>
            <td>{{item.Id}}</td>
            <td>{{item.Name}}</td>
        </tr>
        {{#endeach}}
    <tbody>
</table>
```

* Nesting of multiple `each` blocks is not currently supported.