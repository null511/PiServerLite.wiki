Welcome to the PiServerLite wiki!

## Introduction
This is a small project intended for easily adding HTTP-based interfaces or API support to Raspberry Pi applications, without implementing a full server stack. Its design is based on concepts from Razor, NancyFx, and Moustache templating; capable of rendering the same bootstrap views Visual Studio promotes.

## Features
 - Mono + Raspberry Pi compliant.
 - Master-View chaining.
 - Virtual Content-Directories for serving raw file system objects.
   + Supports automatic mime-type mapping.
 - Handlebar-styled variable injection.
   + Supports *if*, *each*
   + Supports complex variable paths.
   + Supports nesting of multiple conditions and iterators.

## Usage
 - [[Writing your Server]]
 - [[Starting your Server]]
 - [[Master Views]]
 - [[Conditional Blocks]]
 - [[Each Blocks]]
