# Binderoo Host

The Binderoo Host is a static library that gets linked in to your main program. The Host is responsible for loading Client libraries; providing Client libraries with valid function pointers; and, when in rapid iteration mode, unloading old instances of a Client library and loading a new version in a similar state to the old version.

The Binderoo Host is written in C++. Writing the core logic in D is planned. The API will always be available with C++ linkage however.

## Including the Binderoo Host in your project

Using the Host in your program depends on the language you want to use it in

### C++

The following steps are required:

* Include the static library found in "<binderoo_path>/bin/<compiler>/binderoo_host/<platform>/<configuration>"
* Define "<binderoo_path>/binderoo_common/cpp/interface" and "<binderoo_path>/binderoo_host/cpp/interface" as additional include paths
* Fill out all fields of a binderoo::HostConfiguration structure, found in binderoo_host/cpp/interface/binderoo/host.h
* Construct an instance of binderoo::Host

On construction, binderoo::Host will load in all Client libraries in the locations specified; and if rapid iteration is enabled, will start up the notification listener.