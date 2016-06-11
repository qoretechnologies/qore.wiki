Qore supports two kinds of modules:
* [User Modules](https://qore.org/manual/current/lang/html/qore_modules.html#user_modules): modules written in Qore itself; Qore also comes with a set of user modules; see [Module Overview](https://qore.org/manual/current/lang/html/qore_modules.html#mod_overview) for a list of user modules delivered with Qore with links to the module documentation
* [Binary Modules](https://qore.org/manual/current/lang/html/qore_modules.html#binary_modules): modules written in C++ using Qore's C++ API; there are many available from the [qorelanguage github project](https://github.com/qorelanguage); [Module Overview](https://qore.org/manual/current/lang/html/qore_modules.html#mod_overview) also has a list of binary modules; see below for an overview of modules currently under active development

**Current Binary Modules**
The following binary modules are current and regularly maintained:
* [json](https://github.com/qorelanguage/module-json): provides APIs for parsing and generating JSON as well as JSON-RPC server and client services
* [mysql](https://github.com/qorelanguage/module-mysql): provides the `mysql` DBI driver
* [openldap](https://github.com/qorelanguage/module-openldap): provides an LDAP client API
* [oracle](https://github.com/qorelanguage/module-oracle): provides the `oracle` DBI driver
* [pgsql](https://github.com/qorelanguage/module-pgsql): provides the `pgsql` DBI driver for communication with PostgreSQL servers
* [ssh2](https://github.com/qorelanguage/module-ssh2): provides APIs for SSH sessions and SFTP client connections
* [sybase](https://github.com/qorelanguage/module-sybase): provides the `sybase` and `freetds` DBI drivers for access to Sybase and MS SQL Server databases
* [uuid](https://github.com/qorelanguage/module-uuid): provides APIs for UUIDs
* [xml](https://github.com/qorelanguage/module-xml): provides APIs for parsing and generating XML data as well as XML-RPC and SOAP server and client services
* [yaml](https://github.com/qorelanguage/module-yaml): provides APIs for parsing and generating YAML data as well as YAML-RPC (our own protocol) and DataStream (our own protocol) data services with YAML-serialized data over HTTP
