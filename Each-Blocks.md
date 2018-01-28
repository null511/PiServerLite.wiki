In the following example, `Collection` is a `List<T>` of dynamic objects on the view-model. The enumerated values returned are available within the block as keys prefixed with `item`. Nesting of multiple `each` blocks is also supported.

```html
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Flags</th>
        </tr>
    </thead>
    <tbody>
        {{#each Collection.item}}
        <tr>
            <td>{{item.Id}}</td>
            <td>{{item.Name}}</td>
            <td>
                {{#Each item.Flags.flag}}
                    {{flag.Name}}
                {{#EndEach}}
            </td>
        </tr>
        {{#endeach}}
    <tbody>
</table>
```
