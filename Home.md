Welcome to the Qore wiki!

**Latest Release**: https://github.com/qorelanguage/qore/releases/latest

**What is Qore?**  
Qore is an interpreted multithreaded scripting language designed for the rapid development of enterprise software solutions, [logic embedding](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html); Qore features the [world's most advanced garbage collector](Prompt-Collection) supporting C++-style destructors for resource management while supporting automatic memory management as well.

# News
(for development news see [[Status and Direction]])
* **2020-02-12**  
[Qore 0.9.4](https://github.com/qorelanguage/qore/releases/tag/release-0.9.4) released with major new features and bug fixes including:  
  * [DataProvider API](https://docs.qore.org/qore-0.9.4/modules/DataProvider/html/index.html): allows for introspection and interfacing with request-response and record-based systems, technologies, and protocols without requiring any technical knowledge of the system
  * improved support for Unicode character processing
  * added support for low-level socket debugging to all network classes + high-level control in connection classes
  * new language features
  * many new and updated modules
  * many bug fixes
* **2019-03-22**  
[Qore 0.9.2](https://github.com/qorelanguage/qore/releases/tag/release-0.9.2) released with bug fixes including:  
  * fixed a bug in object creation that could result in members of parent classes not being initialized
  * fixed a performance and scalability bug in the SqlUtil module with multithreaded programs
  * other minor bugfixes in Qore and modules
* **2019-03-08**  
[Qore 0.9.1](https://github.com/qorelanguage/qore/releases/tag/release-0.9.1) released with bug fixes including:  
  * fixed serialization to maintain complex types
  * fixed a memory leak in copy constructor handling in complex class hierarchies
  * improved Java integration
  * added support for searches in binary data
  * many other minor bugfixes in Qore and modules

  See the [release notes](https://docs.qore.org/qore-0.9.1/lang/html/release_notes.html) for more info.
* **2019-02-02**  
[Qore 0.9](https://github.com/qorelanguage/qore/releases/tag/release-0.9.0) released with major new features and bug fixes including:  
  * up to 70% reduction of memory usage for Qore programs
  * faster runtime execution through the elimination of atomic-reference-counted and heap-allocated basic types (simple data is stored on the stack or in machine registers instead)
  * [Reflection API](https://docs.qore.org/qore-0.9/modules/reflection/html/index.html)
  * [data and object serialization support](https://docs.qore.org/qore-0.9/lang/html/class_qore_1_1_serializable.html)
  * improved debugging support
  * improved support for interfacing with other languages such as Java including seamless stack trace and exception support for other supported language platforms such as Java
  * many new classes, modules, and other new capabilities in the language platform
  * many bug fixes

  See the [release notes](https://docs.qore.org/qore-0.9/lang/html/release_notes.html) for more info.
* **2018-11-02**  
[Qore 0.8.13.8](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.8) released with bugfixes over Qore 0.8.13.7; see the [Release Notes](https://docs.qore.org/qore-0.8.13.8/lang/html/release_notes.html) for details.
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