**2021-10-05**  
[Qore 1.0.8](https://docs.qore.org/qore-1.0.8/lang/html/release_notes.html) released with bug fixes:
  * fixed stack size reporting for the initial thread to reflect the actual stack size used for better support importing Python modules in Qore and Java
---
**2021-09-27**  
[Qore 1.0.7](https://docs.qore.org/qore-1.0.7/lang/html/release_notes.html) released with bug fixes:
  * [HttpServer](https://docs.qore.org/qore-1.0.7/modules/HttpServer/html/index.html) `HttpServer::addListeners()` has no mechanism for returning errors to the caller
  * [Mapper](https://docs.qore.org/qore-1.0.7/modules/Mapper/html/index.html) fixed bugs handling escaped `.` characters in field names
  * fixed a bug where the return type of map expressions would be reported incorrectly at parse time when the iterator expression was a constant value
  * fixed a bug where the return type of map expressions would be stripped of complex type information at runtime when the iterator experssion was an `AbstractIterator` object
  * added the `<string>::splitRegex()` pseudo-method to allow support for escaped `.` characters in field names
---
**2021-09-21**  
[Qore 1.0.6](https://docs.qore.org/qore-1.0.6/lang/html/release_notes.html) released with bug fixes:
  * [DataProvider](https://docs.qore.org/qore-1.0.6/modules/DataProvider/html/index.html) added the missing `base_type` info key to the input type info hash   
---
**2021-09-17**  
[Qore 1.0.5](https://docs.qore.org/qore-1.0.5/lang/html/release_notes.html) released with bug fixes:
  * [DbDataProvider](https://docs.qore.org/qore-1.0.5/modules/DbDataProvider/html/index.html) fixed the create record API to throw a `DUPLICATE-RECORD` exception when inserting errors happen due to duplicate keys
  * [FreetdsSqlUtil](https://docs.qore.org/qore-1.0.5/modules/FreetdsSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [Mapper](https://docs.qore.org/qore-1.0.5/modules/Mapper/html/index.html) fixed handling of automatically-provided input records with field names with embedded dots; un-deprecated the `allow-dot` and `allow-output-dot` options
  * [MysqlSqlUtil](https://docs.qore.org/qore-1.0.5/modules/MysqlSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [OracleSqlUtil](https://docs.qore.org/qore-1.0.5/modules/OracleSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [PgsqlSqlUtil](https://docs.qore.org/qore-1.0.5/modules/PgsqlSqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
  * [SqlUtil](https://docs.qore.org/qore-1.0.5/modules/SqlUtil/html/index.html) added APIs to allow detection of duplicate error exceptions
---
**2021-09-13**  
[Qore 1.0.4](https://docs.qore.org/qore-1.0.4/lang/html/release_notes.html) released with bug fixes:
  * [DataProvider](https://docs.qore.org/qore-1.0.4/modules/DataProvider/html/index.html) updated with APIs allowing for much faster initialization; `qdp` updated to use the new APIs, providing much faster performance for command line queries
---
**2021-08-23**  
[Qore 1.0.3](https://docs.qore.org/qore-1.0.3/lang/html/release_notes.html) released with bug fixes:
  * [OracleSqlUtil](https://docs.qore.org/qore-1.0.3/modules/OracleSqlUtil/html/index.html) fixed quoting keywords in merge / upsert statements
  * [ServiceNowRestClient](https://docs.qore.org/qore-1.0.3/modules/ServiceNowRestClient/html/index.html) and [ServiceNowRestDataProvider](https://docs.qore.org/qore-1.0.3/modules/ServiceNowRestDataProvider/html/index.html) enabled support for connections with just a username and password
  * added internal C++ APIs for language modules to better support injected APIs  
---
**2021-08-12**  
[Qore 1.0.2](https://docs.qore.org/qore-1.0.2/lang/html/release_notes.html) released with bug fixes:
  * [RestHandler](https://docs.qore.org/qore-1.0.2/modules/RestHandler/html/index.html) bug fixes
---
**2021-07-20**  
[Qore 1.0.1](https://docs.qore.org/qore-1.0.1/lang/html/release_notes.html) released with bug fixes:
  * [HttpServer](https://docs.qore.org/qore-1.0.1/modules/HttpServer/html/index.html) bug fixes
  * Java integration fixes
  * Fixes for importing from and exporting code to Python and Java
  * other fixes
---
**2021-06-24**  
[Qore 1.0](https://docs.qore.org/qore-1.0.0/lang/html/release_notes.html) released with major new features and bug fixes:
  * added support for Alpine Linux
  * added the [thread_local](https://docs.qore.org/qore-1.0.0/lang/html/variables.html#thread_local) keyword for thread-local global variables
  * dynamic Java imports as well as dynamic imports of Qore and Python code into Java using bytecode generation for wrapper classes for seamless interoperability between Java, Python, and Qore
  * other minor features
  * many bug fixes
---
**2021-01-18**  
[Qore 0.9.11](https://github.com/qorelanguage/qore/releases/tag/release-0.9.11) released with bug fixes:
  * [CsvUtil module](https://docs.qore.org/qore-0.9.11/modules/CsvUtil/html/index.html) fixes
  * [DataProvider module](https://docs.qore.org/qore-0.9.11/modules/DataProvider/html/index.html) fixes
  * [FixedLengthUtil module](https://docs.qore.org/qore-0.9.11/modules/FixedLengthUtil/html/index.html) fixes
  * [HttpServer module](https://docs.qore.org/qore-0.9.11/modules/HttpServer/html/index.html) fixes
  * [HttpServerUtil module](https://docs.qore.org/qore-0.9.11/modules/HttpServerUtil/html/index.html) fixes
  * [ServiceNowRestDataProvider module](https://docs.qore.org/qore-0.9.11/modules/ServiceNowRestDataProvider/html/index.html) fixes
  * fixed support for ARM 64-bit CPUs (aarch64)
  * other bug fixes to operators, types, and socket handling
---
**2020-12-20**  
[Qore 0.9.10](https://github.com/qorelanguage/qore/releases/tag/release-0.9.10) released with bug fixes:
  * fixed bugs in the [ServiceNowRestClient](https://docs.qore.org/qore-0.9.10//modules/ServiceNowRestClient/html/index.html) and [ServiceNowRestDataProvider](https://docs.qore.org/qore-0.9.10//modules/ServiceNowRestDataProvider/html/index.html) modules
  * fixed bugs serving HTTP and supporting file content from the filesystem in the [WebUtil](https://docs.qore.org/qore-0.9.10//modules/WebUtil/html/index.html)
---
**2020-12-08**  
[Qore 0.9.9](https://github.com/qorelanguage/qore/releases/tag/release-0.9.9) released with a single bug fix:  
  * additional fixes to REST path handling with schema validators with a base path
---
**2020-11-19**  
[Qore 0.9.8](https://github.com/qorelanguage/qore/releases/tag/release-0.9.8) released with bug fixes including:  
  * fixed parsing / streaming CSV file data when quoted fields also contain the record separator character
  * various WebSocket (server and client) fixes 
  * fixed type errors in the [map operator](https://qoretechnologies.com/manual/qorus/current/qore/lang/html/operators.html#map) when used as a functional operator
  * fixed errors in the [Queue](https://qoretechnologies.com/manual/qorus/current/qore/lang/html/class_qore_1_1_thread_1_1_queue.html) class in methods when negative timeouts are used
---
**2020-11-13**  
[Qore 0.9.7](https://github.com/qorelanguage/qore/releases/tag/release-0.9.7) released with bug fixes including:  
  * fixed bugs handling REST client and server services with REST validators and a base path in the schema
  * fixed type-handling bugs handling data provider options in the [DataProvider](https://docs.qore.org/qore-0.9.7/modules/DataProvider/html/index.html) module
  * other fixes to modules
---
**2020-10-28**  
[Qore 0.9.6](https://github.com/qorelanguage/qore/releases/tag/release-0.9.6) released with bug fixes including:  
  * Fixed several race conditions that could cause stability problems with high-performance multithreaded code
  * Implemented `q_gettid()` as the standard C++ API to get the thread ID, as when `libqore` is initialized from Python or Java and another library provides the `gettid()` function, it resulted core dumps
  * Other fixes to modules and `libqore` functionality
---
**2020-10-26**  
[Qore 0.9.5](https://github.com/qorelanguage/qore/releases/tag/release-0.9.5) released with new features and bug fixes including:  
  * Support for bi-directional Python integration; Python can import Qore code and inherit Qore classes and Qore can inherit and extend Python classes through the new [python module](https://github.com/qorelanguage/module-python) for Qore (which also supplies the `qoreloader` module for Python in the same binary)
  * [CdsRestClient](https://docs.qore.org/qore-0.9.5/modules/CdsRestClient/html/index.html) and [CdsDataProvider](https://docs.qore.org/qore-0.9.5/modules/CdsDataProvider/html/index.html) modules added for Microsoft Common Data Service API access and introspection / automatic interfacing (for Dynamics 365 and related application support)
  * added full native support for ARM processors
  * many improvements and fixes to existing functionality
---
**2020-02-12**  
[Qore 0.9.4](https://github.com/qorelanguage/qore/releases/tag/release-0.9.4) released with major new features and bug fixes including:  
  * [DataProvider API](https://docs.qore.org/qore-0.9.4/modules/DataProvider/html/index.html): allows for introspection and interfacing with request-response and record-based systems, technologies, and protocols without requiring any technical knowledge of the system
  * improved support for Unicode character processing
  * added support for low-level socket debugging to all network classes + high-level control in connection classes
  * new language features
  * many new and updated modules
  * many bug fixes

  See the [release notes](https://docs.qore.org/qore-0.9.4/lang/html/release_notes.html) for more info.

---  
**2019-03-22**  
[Qore 0.9.2](https://github.com/qorelanguage/qore/releases/tag/release-0.9.2) released with bug fixes including:  
  * fixed a bug in object creation that could result in members of parent classes not being initialized
  * fixed a performance and scalability bug in the SqlUtil module with multithreaded programs
  * other minor bugfixes in Qore and modules

  See the [release notes](https://docs.qore.org/qore-0.9.2/lang/html/release_notes.html) for more info.

---
**2019-03-08**  
[Qore 0.9.1](https://github.com/qorelanguage/qore/releases/tag/release-0.9.1) released with bug fixes including:  
  * fixed serialization to maintain complex types
  * fixed a memory leak in copy constructor handling in complex class hierarchies
  * improved Java integration
  * added support for searches in binary data
  * many other minor bugfixes in Qore and modules

  See the [release notes](https://docs.qore.org/qore-0.9.1/lang/html/release_notes.html) for more info.

---
**2019-02-02**  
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

---
**2018-11-02**  
[Qore 0.8.13.8](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.8) released with bugfixes over Qore 0.8.13.7; see the [Release Notes](https://docs.qore.org/qore-0.8.13.8/lang/html/release_notes.html) for details.

---
**2018-09-11**  
[Qore 0.8.13.7](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.7) released with bugfixes over Qore 0.8.13.6; see the [Release Notes](https://docs.qore.org/qore-0.8.13.7/lang/html/release_notes.html) for details.

---
**2018-07-11**  
[Qore 0.8.13.6](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.6) released with bugfixes over Qore 0.8.13.5; see the [Release Notes](https://docs.qore.org/qore-0.8.13.6/lang/html/release_notes.html) for details.

---
**2018-05-21**  
[Qore 0.8.13.5](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.5) released with important bugfixes over Qore 0.8.13.4; see the [Release Notes](https://docs.qore.org/qore-0.8.13.5/lang/html/release_notes.html) for details.

---
**2018-04-22**  
[Qore 0.8.13.4](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.4) released with important bugfixes over Qore 0.8.13.3 as well as debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.4/lang/html/release_notes.html) for details.

---
**2018-04-03**  
[Qore 0.8.13.3](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.3) released with important bugfixes over Qore 0.8.13.2 as well as debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.3/lang/html/release_notes.html) for details.

---
**2018-01-23**  
[Qore 0.8.13.2](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.2) released with important bugfixes over Qore 0.8.13.1, including server-side WebSocket fixes and many debugging improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.13.2/lang/html/release_notes.html) for details.

---
**2017-12-18**  
[Qore 0.8.13.1](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13.1) released with major bugfixes over Qore 0.8.13; see the [Release Notes](https://docs.qore.org/qore-0.8.13.1/lang/html/release_notes.html) for details.

---
**2017-09-29**  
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

---
**2017-07-27**  
[Qore 0.8.12.11](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.11) released with bug fixes and stability improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.12.11/lang/html/release_notes.html) for details

---
**2017-06-12**  
[Qore 0.8.12.10](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.10) released with bug fixes and stability improvements; see the [Release Notes](https://docs.qore.org/qore-0.8.12.10/lang/html/release_notes.html) for details

---
**2017-03-27**  
[Qore 0.8.12.9](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.9) released with bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.9/lang/html/release_notes.html) for details

---
**2017-03-09**  
[Qore 0.8.12.8](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.8) released with bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.8/lang/html/release_notes.html) for details

---
**2017-02-21**  
[Qore 0.8.12.7](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.7) released with significant performance improvements to [prompt collection](https://qore.org/manual/qore-0.8.12/lang/html/container_data_types.html#object_scope_and_gc) and additional bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.7/lang/html/release_notes.html) for details

---
**2017-02-02**  
[Qore 0.8.12.6](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.6) released with bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.6/lang/html/release_notes.html) for details

---
**2016-12-28**  
[Qore 0.8.12.5](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.5) released with the new [SalesforceRestClient](https://docs.qore.org/qore-0.8.12.5/modules/SalesforceRestClient/html/index.html) module plus bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.5/lang/html/release_notes.html) for details

---
**2016-11-22**  
[Qore 0.8.12.4](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.4) released with bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.4/lang/html/release_notes.html) for details

---
**2016-09-30**  
[Qore 0.8.12.3](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.3) released with bug and stability fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.3/lang/html/release_notes.html) for details

---
**2016-09-12**  
[Qore 0.8.12.2](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.2) released minor bug fixes; see the [Release Notes](https://docs.qore.org/qore-0.8.12.2/lang/html/release_notes.html) for details

---
**2016-09-05**  
[Qore 0.8.12.1](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12.1) released with many bug and stability fixes; see the [release notes](https://docs.qore.org/qore-0.8.12.1/lang/html/release_notes.html) for details  

---
**2016-06-04**  
[Qore 0.8.12](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12) is a major new release with many new features and hundreds of bug fixes and packaging fixes.  Highlights include:
* Support for [Prompt Collection / Deterministic Garbage Collection](https://qore.org/manual/qore-0.8.12/lang/html/container_data_types.html#object_scope_and_gc)
* Support for Bulk DML (large volume SQL operations in one server round-trip) in the [Mapper](https://qore.org/manual/qore-0.8.12/modules/Mapper/html/index.html), [TableMapper](https://qore.org/manual/qore-0.8.12/modules/TableMapper/html/index.html), [SqlUtil](https://qore.org/manual/qore-0.8.12/modules/SqlUtil/html/index.html) and the new [BulkSqlUtil](https://qore.org/manual/qore-0.8.12/modules/BulkSqlUtil/html/index.html) modules
* Standardized function naming convention, many significant design and implementation fixes and improvements
* Numerous new functions, methods, constants, operators, and user modules
* Greatly improved support on Windows
* Hundreds of bug fixes

See the [release notes](https://qore.org/manual/qore-0.8.12/lang/html/release_notes.html) for details.

For binaries for various Linux distributions, see http://software.opensuse.org/download.html?project=home%3Adavidnichols&package=qore