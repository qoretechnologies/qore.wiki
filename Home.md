Welcome to the Qore wiki!

**Latest Release**: https://github.com/qorelanguage/qore/releases/latest

**What is Qore?**  
Qore is an interpreted multithreaded scripting language designed for the rapid development of enterprise software solutions, [logic embedding](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html); Qore features the [world's most advanced garbage collector](Prompt-Collection) supporting C++-style destructors for resource management while supporting automatic memory management as well.

Qore also supports interoperability between [Java](https://github.com/qorelanguage/module-jni) and [Python](https://github.com/qorelanguage/module-python); Java and Python APIs to be used directly in Qore (and for classes in those languages to be extended in Qore for example); the [python module](https://github.com/qorelanguage/module-python) also implements the Python `qoreloader` module in the same binary, allowing Python to dynamically import Qore and Java APIs and for Qore and Java classes to be extended by subclassing them in Python.  The [jni module](https://github.com/qorelanguage/module-jni) also support dynamic imports of Qore and Python code in Java using dynamic bytecode generation for wrapper Java classes supported by a custom compiler and a custom classloader.  See the previous links for more information.

# News
(for development news see [[Status and Direction]])
* Latest: **2021-08-23**  
[Qore 1.0.3](https://docs.qore.org/qore-1.0.3/lang/html/release_notes.html) released with bug fixes:
  * [OracleSqlUtil](https://docs.qore.org/qore-1.0.3/modules/OracleSqlUtil/html/index.html) fixed quoting keywords in merge / upsert statements
  * [ServiceNowRestClient](https://docs.qore.org/qore-1.0.3/modules/ServiceNowRestClient/html/index.html) and [ServiceNowRestDataProvider](https://docs.qore.org/qore-1.0.3/modules/ServiceNowRestDataProvider/html/index.html) enabled support for connections with just a username and password
  * added internal C++ APIs for language modules to better support injected APIs  
* ...
* **2021-06-24**  
[Qore 1.0](https://docs.qore.org/qore-1.0.0/lang/html/release_notes.html) released with major new features and bug fixes:
  * added support for Alpine Linux
  * added the [thread_local](https://docs.qore.org/qore-1.0.0/lang/html/variables.html#thread_local) keyword for thread-local global variables
  * dynamic Java imports as well as dynamic imports of Qore and Python code into Java using bytecode generation for wrapper classes for seamless interoperability between Java, Python, and Qore
  * other minor features
  * many bug fixes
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