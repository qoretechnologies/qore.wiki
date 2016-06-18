**Why should you use Qore?  What makes Qore special?**

There are two major features that make Qore unique:
* it is an **interpreted scripting language** with fundamental support for **multithreading** and **thread-safe programming**; all aspects of the language are thread-safe
* it supports **C++-like destructors** for resource-management and exception-safe programming (i.e. the [RAII idiom](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)) and also **automatic memory management** (in a context where cyclic directed graphs of objects are possible; see [Prompt Collection](https://github.com/qorelanguage/qore/wiki/Prompt-Collection) for more information on Qore's completely deterministic garbage collection implementation)

These features are a bit technical, but if you've ever wanted to write multi-threaded code in a scripting language, or wondered why other languages with automatic memory management don't support C++-like destructors but have garbage collection approaches without user-controllable finalization / destruction, Qore may be for you.

Additionally, Qore supports logic embedding and sandboxing, optional string typing, features a well-defined testing infrastructure, etc, see below for a more detailed list of language features.

The following is a more detailed list of high-level features of Qore:
* Qore is an interpreted scripting language (like [Perl](https://www.perl.org/), [Python](https://www.python.org/), [Ruby](https://www.ruby-lang.org/), etc)
* Qore features automatic memory management; programmers don't need to perform manual memory management (like most scripting languages and enterprise languages like [Java](https://www.java.com) and [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language))/[.NET](https://en.wikipedia.org/wiki/.NET_Framework)/[CLR](https://en.wikipedia.org/wiki/Common_Language_Runtime))
* Qore supports logic embedding and sandboxing (like [Lua](https://www.lua.org/))
* Qore supports multithreading and thread-safe programming (similar to [Java](https://www.java.com))
* Qore supports object-oriented programming (similar to [C++](https://en.wikipedia.org/wiki/C%2B%2B) and [Java](https://www.java.com))
* Qore supports exceptions and exception handling ([try/catch](https://docs.qore.org/current/lang/html/statements.html#try), similar to [Java](https://www.java.com))
* Qore supports weakly-typed development (like most scripting languages such as [Perl](https://www.perl.org/), [Python](https://www.python.org), [Ruby](https://www.ruby-lang.org/), etc)
* Qore supports strong type restrictions with parse-time validation and run-time optimizations with typed code (similar to enterprise languages like [Java](https://www.java.com) and [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language))/[.NET](https://en.wikipedia.org/wiki/.NET_Framework)/[CLR](https://en.wikipedia.org/wiki/Common_Language_Runtime)))
* Qore supports functional extensions such as the [map](https://docs.qore.org/current/lang/html/operators.html#map), [foldl](https://docs.qore.org/current/lang/html/operators.html#foldl), and [foldr](https://docs.qore.org/current/lang/html/operators.html#foldr) operators (similar to [Python](https://www.python.org), inspired by [Haskell](https://www.haskell.org))
* Qore supports multiple inheritance (similar to [C++](https://en.wikipedia.org/wiki/C%2B%2B))
* Qore supports the definition of interfaces through the definition of classes with all [abstract methods](https://docs.qore.org/current/lang/html/qore_classes.html#abstract) (similar to [Java](https://www.java.com))
* Qore supports destructors (the [RAII programming idiom](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)) for scope-based resource management and exception-safe programming (like [C++](https://en.wikipedia.org/wiki/C%2B%2B))
* Qore supports lexical-scope-based resource management and exception-safe programming with the [on_exit](https://docs.qore.org/current/lang/html/statements.html#on_exit), [on_success](https://docs.qore.org/current/lang/html/statements.html#on_success), and [on_error](https://docs.qore.org/current/lang/html/statements.html#on_error) statements (inspired by [D](https://en.wikipedia.org/wiki/D_(programming_language)))
* Qore supports [[Prompt Collection]] or completely deterministic garbage collection (unique to Qore)
* Qore features high-level APIs for SQL, schema, and DBA management, HTTP, REST, *-RPC, SOAP, and other HTTP- and non-HTTP-based protocols, data mapping and interfacing, and much more, see [[Modules]] for more information