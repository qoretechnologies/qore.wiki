Qore supports two kinds of modules:
* [User Modules](https://qore.org/manual/current/lang/html/qore_modules.html#user_modules): modules written in Qore itself; Qore also comes with a set of user modules; see [Module Overview](https://qore.org/manual/current/lang/html/qore_modules.html#mod_overview) for a list of user modules delivered with Qore with links to the module documentation
* [Binary Modules](https://qore.org/manual/current/lang/html/qore_modules.html#binary_modules): modules written in C++ using Qore's C++ API; there are many available from the [qorelanguage github project](https://github.com/qorelanguage); also from the Qore documentation, [Module Overview](https://qore.org/manual/current/lang/html/qore_modules.html#mod_overview) has a list of binary modules, additionally see below for an overview of modules currently under active development

**Current Binary Modules**  
The following binary modules are current and regularly maintained:

Module|Docs|Description
---|---|---
[json](https://github.com/qorelanguage/module-json)|[HTML](http://www.qore.org/manual/modules/json/current/json/html/index.html)|provides APIs for parsing and generating JSON as well as JSON-RPC server and client services
[linenoise](https://github.com/qorelanguage/module-linenoise)|[HTML](http://www.qore.org/manual/modules/linenoise/current/index.html)|provides a readline-like API for command-line processing, line completion, and history
[magic](https://github.com/qorelanguage/module-magic)|[HTML](http://www.qore.org/manual/modules/magic/current/index.html)|provides a file-type matching API
[mysql](https://github.com/qorelanguage/module-mysql)|[HTML](http://www.qore.org/manual/modules/mysql/current/index.html)|provides the `mysql` DBI driver
[openldap](https://github.com/qorelanguage/module-openldap)|[HTML](http://www.qore.org/manual/modules/openldap/current/index.html)|provides an LDAP client API
[oracle](https://github.com/qorelanguage/module-oracle)|[HTML](http://www.qore.org/manual/modules/oracle/current/oracle/html/index.html)|provides the `oracle` DBI driver
[pgsql](https://github.com/qorelanguage/module-pgsql)|[HTML](http://www.qore.org/manual/modules/pgsql/current/index.html)|provides the `pgsql` DBI driver for communication with PostgreSQL servers
[ssh2](https://github.com/qorelanguage/module-ssh2)|[HTML](http://www.qore.org/manual/modules/ssh2/current/ssh2/html/index.html)|provides APIs for SSH sessions and SFTP client connections
[sybase](https://github.com/qorelanguage/module-sybase)|[HTML](http://www.qore.org/manual/modules/sybase/current/index.html)|provides the `sybase` and `freetds` DBI drivers for access to Sybase and MS SQL Server databases
[sysconf](https://github.com/qorelanguage/module-sysconf)|[HTML](http://www.qore.org/manual/modules/sysconf/current/index.html)|provides an API for system configuration info
[uuid](https://github.com/qorelanguage/module-uuid)|[HTML](http://www.qore.org/manual/modules/uuid/current/index.html)|provides APIs for UUIDs
[xml](https://github.com/qorelanguage/module-xml)|[HTML](http://www.qore.org/manual/modules/xml/current/xml/html/index.html)|provides APIs for parsing and generating XML data as well as XML-RPC and SOAP server and client services
[yaml](https://github.com/qorelanguage/module-yaml)|[HTML](http://www.qore.org/manual/modules/yaml/current/yaml/html/index.html)|provides APIs for parsing and generating YAML data as well as [YAML-RPC](http://www.qore.org/manual/modules/yaml/current/YamlRpcClient/html/index.html#YAMLRPC) and [DataStream](http://www.qore.org/manual/modules/yaml/current/DataStreamUtil/html/index.html#datastreamprotocol) data services with YAML-serialized data over HTTP
