# Binderoo Client

A Binderoo Client is a dynamic library designed to both import and export C/C++ compatible functions. Through these functions, a rapid iteration framework is established.

The only current Binderoo Client is written with the [D programming language](http://dlang.org/). As such, you will be required to write your code with D.

## Binderoo Client features

The Binderoo Client code has several features that a programmer can use in their code:

* Binding - The core functionality for exposing code from the library; and importing code from the Binderoo Host that has loaded a Client.
* Math - A math library containing common functionality used in game engines.
* Scripting - A REPL-esque set of functionality that allows you to evaluate functions on objects with strings.
* Util - Common functionality used by the rest of the Client library; also useful for programmers in general.

## Binderoo Client requirements

A Binderoo Client must be compiled as a dynamic library. To that end, simply importing every file in binderoo_client/d/src and compiling all code as a dynamic library is all that is required to create a valid Client.

On Windows, this can be achieved easily with the following:

* Visual Studio 2015
* [DMD 2.071.1 for Windows](http://downloads.dlang.org/releases/2016/dmd.2.071.1.windows.zip) (**NOTE:** later versions are currently not supported)
* [Visual D 0.3.44b1](https://github.com/dlang/visuald/releases/download/v0.3.44-beta1/VisualD-v0.3.44-beta1.exe)
* Create a Visual D project
* Drag and drop the entire contents of binderoo_client/d/src in to your new project
* Set the project to compile as a DLL
* Compile

From here, you can write new code and load it in a Binderoo Host.