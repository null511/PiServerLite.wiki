## Context
First we must define the context of the servers operation. The minimal requirements include an optional URI path, and a required HTTP port (_default_ 80).

```c#
var httpContext = new HttpReceiverContext {
    HttpPort = 80,
    ListenerPath = "http://localhost/myServer",
};
```

## Content
You will most likely also want to serve content from the file system, such as `.css` and `.js` files. Content can be mapped to a virtual directory by adding a `ContentDirectory` to the `HttpReceiverContext`.

```c#
// Content is located at <bin>\Content\...
// and mapped to url ~/Content/...
var contentDirectory = new ContentDirectory {
    DirectoryPath = Path.Combine(_AssemblyPath, "Content"),
    UrlPath = "/Content/",
};

httpContext.ContentDirectories.Add(contentDirectory);
```
\* `_AssemblyPath` is the directory where our assembly file is located. This is useful when the applications working-directory is not the root directory.

## Views
To enable the use of _views_ in our application, we must first define the root directory where they will be retrieved from.

```c#
// Views are located at <bin>\Views\...
var viewPath = Path.Combine(_AssemblyPath, "Views");
httpContext.Views.AddFolderFromExternal(viewPath);
```

\* `_AssemblyPath` is the directory where our assembly file is located. This is useful when the applications working-directory is not the root directory.