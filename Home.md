Welcome to the Qore wiki!

**Latest Release**: https://github.com/qorelanguage/qore/releases/latest

**What is Qore?**  
Qore is an interpreted multithreaded scripting language designed for the rapid development of enterprise software solutions, [logic embedding](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html); Qore features the [world's most advanced garbage collector](Prompt-Collection) supporting C++-style destructors for resource management while supporting automatic memory management as well.

# News
(for development news see [[Status and Direction]])
* **2018-11-02**  
[Qore 0.8.13.8](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.8) released with bugfixes over Qore 0.8.13.7; see the [Release Notes](https://docs.qore.org/qore-0.8.13.8/lang/html/release_notes.html) for details.
* **2018-09-11**  
[Qore 0.8.13.7](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.7) released with bugfixes over Qore 0.8.13.6; see the [Release Notes](https://docs.qore.org/qore-0.8.13.7/lang/html/release_notes.html) for details.
* **2018-07-11**  
[Qore 0.8.13.6](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.6) released with bugfixes over Qore 0.8.13.5; see the [Release Notes](https://docs.qore.org/qore-0.8.13.6/lang/html/release_notes.html) for details.
* **2018-05-21**  
[Qore 0.8.13.5](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.5) released with important bugfixes over Qore 0.8.13.4 as well as debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.5/lang/html/release_notes.html) for details.
* **2018-04-22**  
[Qore 0.8.13.4](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.4) released with important bugfixes over Qore 0.8.13.3 as well as debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.4/lang/html/release_notes.html) for details.
* **2018-04-03**  
[Qore 0.8.13.3](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.3) released with important bugfixes over Qore 0.8.13.2 as well as debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.3/lang/html/release_notes.html) for details.
* **2018-01-23**  
[Qore 0.8.13.2](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.2) released with important bugfixes over Qore 0.8.13.1, including server-side WebSocket fixes and many debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.2/lang/html/release_notes.html) for details.
* **2017-12-18**  
[Qore 0.8.13.1](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.1) released with major bugfixes over Qore 0.8.13; see the [Release Notes](https://docs.qore.org/qore-0.8.13.1/lang/html/release_notes.html) for details.
* **2017-09-29**  
[Qore 0.8.13](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13) released with major new features and bug fixes including:  
  * [Input](https://docs.qore.org/qore-0.8.13/lang/html/class_qore_1_1_input_stream.html)/[Output](https://docs.qore.org/qore-0.8.13/lang/html/class_qore_1_1_output_stream.html) stream APIs
  * Vastly improved [type system](https://docs.qore.org/qore-0.8.13/lang/html/data_type_declarations.html) with complex type support
  * [Lazy evaluation](https://docs.qore.org/current/lang/html/operators.html#op_functional) for functional and list operators
  * Improved operators; [list](https://docs.qore.org/qore-0.8.13/lang/html/container_data_types.html#list_slicing), [string](https://docs.qore.org/qore-0.8.13/lang/html/basic_data_types.html#string_slicing), [binary](https://docs.qore.org/qore-0.8.13/lang/html/basic_data_types.html#string_slicing) slice operators, the [".." range operator](https://docs.qore.org/qore-0.8.13/lang/html/operators.html#range_operator), improved [new](https://docs.qore.org/qore-0.8.13/lang/html/operators.html#new), [cast<>](https://docs.qore.org/qore-0.8.13/lang/html/operators.html#cast), and [instanceof](https://docs.qore.org/qore-0.8.13/lang/html/operators.html#instanceof) operators, lazy evaluation of functional and list operators, more
  * Client/server [REST schema validation](https://docs.qore.org/current/modules/RestSchemaValidator/html/index.html) including [Swagger](https://docs.qore.org/current/modules/Swagger/html/index.html) support and client/server code and message generation from REST schemas
  * Improved encryption support including AES encryption, encryption/decryption streams, support for AAD and MACs
  * Improved HTTPS and SSL security support with addition X.509 certificate support including automatic certificate verification in client and server contexts
  * Universal [connection API](https://docs.qore.org/qore-0.8.13/modules/ConnectionProvider/html/index.html) 
  * Support for binding output placeholder buffers for [result sets](https://docs.qore.org/qore-0.8.13/lang/html/class_qore_1_1_s_q_l_1_1_datasource.html#resultset_output_binding) that return an [SQLStatement](https://docs.qore.org/qore-0.8.13/lang/html/class_qore_1_1_s_q_l_1_1_s_q_l_statement.html) object for more efficient piecewise processing of DB stored procedure/function calls that return very large result sets
  * Strong encapsulation support (ex: `private:internal`)
  * Deterministic garbage collection performance improvements with large cycles
  * Debugging support and APIs including remote network debugging
  * [Language Server Protocol](https://en.wikipedia.org/wiki/Language_Server_Protocol) support for Qore in the new `astparser` module for rich language support in IDEs such as the [Visual Studio Code Qore Extension](https://github.com/qorelanguage/qore-vscode)
  * much more

  see the [Release Notes](https://docs.qore.org/qore-0.8.12.11/lang/html/release_notes.html) for details
[Qore 0.8.13]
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