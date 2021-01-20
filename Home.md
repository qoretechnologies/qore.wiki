Welcome to the Qore wiki!

**Latest Release**: https://github.com/qorelanguage/qore/releases/latest

**What is Qore?**  
Qore is an interpreted multithreaded scripting language designed for the rapid development of enterprise software solutions, [logic embedding](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html); Qore features the [world's most advanced garbage collector](Prompt-Collection) supporting C++-style destructors for resource management while supporting automatic memory management as well.

Qore also supports dynamically importing [Java](https://github.com/qorelanguage/module-jni) and [Python](https://github.com/qorelanguage/module-python) code; allowing Java and Python APIs to be used directly in Qore (and for classes in those languages to be extended in Qore for example); the [python module](https://github.com/qorelanguage/module-python) also implements the Python `qoreloader` module in the same binary, allowing Python to dynamically import Qore and Java APIs and for Qore and Java classes to be extended by subclassing them in Python.  See the previous links for more information.

# News
(for development news see [[Status and Direction]])
* **2021-01-18**  
[Qore 0.9.11](https://github.com/qorelanguage/qore/releases/tag/release-0.9.11) released with bug fixes:
  * [CsvUtil module](https://docs.qore.org/qore-0.9.11/modules/CsvUtil/html/index.html) fixes
  * [DataProvider module](https://docs.qore.org/qore-0.9.11/modules/DataProvider/html/index.html) fixes
  * [FixedLengthUtil module](https://docs.qore.org/qore-0.9.11/modules/FixedLengthUtil/html/index.html) fixes
  * [HttpServer module](https://docs.qore.org/qore-0.9.11/modules/HttpServer/html/index.html) fixes
  * [HttpServerUtil module](https://docs.qore.org/qore-0.9.11/modules/HttpServerUtil/html/index.html) fixes
  * [ServiceNowRestDataProvider module](https://docs.qore.org/qore-0.9.11/modules/ServiceNowRestDataProvider/html/index.html) fixes
  * fixed support for ARM 64-bit CPUs (aarch64)
  * other bug fixes to operators, types, and socket handling
* **2020-12-20**  
[Qore 0.9.10](https://github.com/qorelanguage/qore/releases/tag/release-0.9.10) released with bug fixes:
  * fixed bugs in the [ServiceNowRestClient](https://docs.qore.org/qore-0.9.10//modules/ServiceNowRestClient/html/index.html) and [ServiceNowRestDataProvider](https://docs.qore.org/qore-0.9.10//modules/ServiceNowRestDataProvider/html/index.html) modules
  * fixed bugs serving HTTP and supporting file content from the filesystem in the [WebUtil](https://docs.qore.org/qore-0.9.10//modules/WebUtil/html/index.html) module
* **2020-12-08**  
[Qore 0.9.9](https://github.com/qorelanguage/qore/releases/tag/release-0.9.9) released with a single bug fix:  
  * additional fixes to REST path handling with schema validators with a base path
* **2020-11-19**  
[Qore 0.9.8](https://github.com/qorelanguage/qore/releases/tag/release-0.9.8) released with bug fixes including:  
  * fixed parsing / streaming CSV file data when quoted fields also contain the record separator character
  * various WebSocket (server and client) fixes 
  * fixed type errors in the [map operator](https://qoretechnologies.com/manual/qorus/current/qore/lang/html/operators.html#map) when used as a functional operator
  * fixed errors in the [Queue](https://qoretechnologies.com/manual/qorus/current/qore/lang/html/class_qore_1_1_thread_1_1_queue.html) class in methods when negative timeouts are used
* **2020-11-13**  
[Qore 0.9.7](https://github.com/qorelanguage/qore/releases/tag/release-0.9.7) released with bug fixes including:  
  * fixed bugs handling REST client and server services with REST validators and a base path in the schema
  * fixed type-handling bugs handling data provider options in the [DataProvider](https://docs.qore.org/qore-0.9.7/modules/DataProvider/html/index.html) module
  * other fixes to modules
* **2020-10-28**  
[Qore 0.9.6](https://github.com/qorelanguage/qore/releases/tag/release-0.9.6) released with bug fixes including:  
  * Fixed several race conditions that could cause stability problems with high-performance multithreaded code
  * Implemented `q_gettid()` as the standard C++ API to get the thread ID, as when `libqore` is initialized from Python or Java and another library provides the `gettid()` function, it resulted core dumps
  * Other fixes to modules and `libqore` functionality
* **2020-10-26**  
[Qore 0.9.5](https://github.com/qorelanguage/qore/releases/tag/release-0.9.5) released with new features and bug fixes including:  
  * Support for bi-directional Python integration; Python can import Qore code and inherit Qore classes and Qore can inherit and extend Python classes through the new [python module](https://github.com/qorelanguage/module-python) for Qore (which also supplies the `qoreloader` module for Python in the same binary)
  * [CdsRestClient](https://docs.qore.org/qore-0.9.5/modules/CdsRestClient/html/index.html) and [CdsDataProvider](https://docs.qore.org/qore-0.9.5/modules/CdsDataProvider/html/index.html) modules added for Microsoft Common Data Service API access and introspection / automatic interfacing (for Dynamics 365 and related application support)
  * added full native support for ARM processors
  * many improvements and fixes to existing functionality
* [[All News]]

# Documentation
* [Qore Programming Language Reference Manual](https://docs.qore.org/current)
* [All Documentation](https://docs.qore.org) (modules, older versions, etc)

# Info
* [[Modules]]
* [[Status and Direction]]
* [[Prompt Collection]]
* [[Why Use Qore?]]
* [[FAQs|Qore Programming FAQs]]
* [[HowTos]]
* [[Did You Know?]]

# Source and Downloads
* [[General Source and Download Info]]
 * [[MacPorts]]
 * [[FreeBSD]]
 * [[openSUSE Build Service]] (RPMs for Linux, RHEL, CentOS, Fedora, etc)
 * [[pkgsrc]]
 * [[Arch Linux]]
 * [[MS Windows]]

# Qore Development
* [[Development Guidelines|DevelopmentGuidelines]]
  * [[Oracle Bind By Value Howto]]
  * [[Documentation Guidelines]]
* [[ProTips]]
* [[Naming Conventions]]
* [[Coding Standards]]
* [[Qore Release Process]]
* [[Debugger Tutorial]]
* [[Debugger Implementation]]

# C++ Development
* [[QA]]

# qore-llvm design
* currently dormant

# Other Stuff
* [Qore Wikipedia page](https://en.wikipedia.org/wiki/Qore_(programming_language))
* [Qore Programming Language Blog](http://qoreprogramminglanguage.blogspot.com)
* [Qore Visual Studio Code Language Extension](https://marketplace.visualstudio.com/items?itemName=qoretechnologies.qore-vscode)