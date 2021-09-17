Welcome to the Qore wiki!

**Latest Release**: https://github.com/qorelanguage/qore/releases/latest

**What is Qore?**  
Qore is an interpreted multithreaded scripting language designed for the rapid development of enterprise software solutions, [logic embedding](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html); Qore features the [world's most advanced garbage collector](Prompt-Collection) supporting C++-style destructors for resource management while supporting automatic memory management as well.

Qore also supports interoperability between [Java](https://github.com/qorelanguage/module-jni) and [Python](https://github.com/qorelanguage/module-python); Java and Python APIs to be used directly in Qore (and for classes in those languages to be extended in Qore for example); the [python module](https://github.com/qorelanguage/module-python) also implements the Python `qoreloader` module in the same binary, allowing Python to dynamically import Qore and Java APIs and for Qore and Java classes to be extended by subclassing them in Python.  The [jni module](https://github.com/qorelanguage/module-jni) also support dynamic imports of Qore and Python code in Java using dynamic bytecode generation for wrapper Java classes supported by a custom compiler and a custom classloader.  See the previous links for more information.

# News
(for development news see [[Status and Direction]])
* Latest: **2021-09-17**  
[Qore 1.0.5](https://docs.qore.org/qore-1.0.5/lang/html/release_notes.html) released with bug fixes:
  * [DbDataProvider](https://docs.qore.org/qore-1.0.5/modules/DbDataProvider/html/index.html) fixed the create record API to throw a `DUPLICATE-RECORD` exception when inserting errors happen due to duplicate keys
  * [FreetdsSqlUtil](https://docs.qore.org/qore-1.0.5/modules/FreetdsSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [Mapper](https://docs.qore.org/qore-1.0.5/modules/Mapper/html/index.html) fixed handling of automatically-provided input records with field names with embedded dots; un-deprecated the `allow-dot` and `allow-output-dot` options
  * [MysqlSqlUtil](https://docs.qore.org/qore-1.0.5/modules/MysqlSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [OracleSqlUtil](https://docs.qore.org/qore-1.0.5/modules/OracleSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [PgsqlSqlUtil](https://docs.qore.org/qore-1.0.5/modules/PgsqlSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [SqlUtil](https://docs.qore.org/qore-1.0.5/modules/SqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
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