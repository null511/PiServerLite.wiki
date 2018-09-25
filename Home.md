## Introduction
This is a small project intended for easily adding HTTP-based interfaces or API support to Raspberry Pi applications, without implementing a full server stack. Its design is based on concepts from Razor, NancyFx, and Moustache templating; capable of rendering the same bootstrap views Visual Studio promotes.

## Features
 - [Mono](https://www.mono-project.com/) compliant; includes support for Raspberry Pi devices.
 - Compiled for .Net Framework 4.5 and .Net Standard 2.0; supports .Net Core.
 - Master and Child View chaining. Define your views using separate and reusable components.
 - Virtual Content-Directories for serving raw file system objects, without automatic and custom mime-type mapping.
 - Handlebar-styled variable injection.
   + Supports *if*, *each*
   + Supports complex variable paths.
   + Supports nesting of multiple conditions and iterators.
 - Attribute-based pre/post filtering of HTTP methods.
