**HowTo: Implement Automatic Schema Management**

> **Note**: *WIP*

If you need to store data in a database for your application or script, you can use the [Schema](https://docs.qore.org/current/modules/Schema/html/index.html) module for creating and managing that schema for your application or script.

# Schema Alignment

The [Schema](https://docs.qore.org/current/modules/Schema/html/index.html) module's approach is based on *schema alignment*.  Your Qore code will contain data structures and configuration that provide a description of the schema.  In your application/script, you will then call [AbstractSchema::align()](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html#a928250743f47bb99edc22949685799b1) to execute the alignment logic, which compares the database with the description and aligns the database with the schema description.

Schema alignment provides for automatic creation, upgrades, and even downgrades of your application's DB schema.

# [Schema](https://docs.qore.org/current/modules/Schema/html/index.html) Module Classes

Qore's [Schema](https://docs.qore.org/current/modules/Schema/html/index.html) module provides a high-level API on top of [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) for automatic schema management.

The [Schema](https://docs.qore.org/current/modules/Schema/html/index.html) module provides two main classes for schema management:
* [AbstractSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html): provides the majority of the schema-management functionality
* [AbstractVersionedSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_versioned_schema.html): extends [AbstractSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html) by adding version-aware logic to schema management actions

The main difference between [AbstractVersionedSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_versioned_schema.html) and [AbstractSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html) is that [AbstractVersionedSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_versioned_schema.html) will verify the schema version before running the schema alignment process on the schema; the schema alignment process is skipped by default if the schema is already at the required version level (but alignment can be forced even in this case).  This is performed by storing the schema version string somewhere in the schema itself as reference data.  This is a very useful feature for large, complex schemas where the alignment check can take a noticeable amount of time to run.

In this HowTo, the [AbstractVersionedSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_versioned_schema.html) class will be covered, since it is a straightforward but useful extension to the [AbstractSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html) class.

# Schema Descriptions

Schema descriptions are made as data structures returned from methods in the [AbstractSchema](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html) subclass.

## Table Descriptions

Tables are defined as [table description hashes](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#table_desc_hash) as returned by [AbstractSchema::getTablesImpl()](https://docs.qore.org/current/modules/Schema/html/class_schema_1_1_abstract_schema.html#a6f6bf8101c88072650a938db8b47cfc6)

The [table description hashes](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#table_desc_hash) describe various attributes of the table in various keys as follows:
* `columns`: a hash of column descriptions
* `primary_key`: a description of the primary key


