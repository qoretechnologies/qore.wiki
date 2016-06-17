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
* `columns`: a [hash of column descriptions](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#column_desc_hash) (this is the only key required in the hash)
* `primary_key`: a [hash describing the primary key](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#pk_desc_hash)
* `indexes`: a [hash describing indexes on the table](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#index_desc_hash)
* `foreign_constraints`: a [hash describing foreign constraints](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#fk_desc_hash)
* `unique_constraints`: a [hash describing unique constraints](https://docs.qore.org/current/modules/SqlUtil/html/schema_management.html#uk_desc_hash)
* `triggers`: a hash describing triggers on the table, normally under the `driver` key since triggers are DB-specific

For example:
```Perl
# customer type reference table
const T_CustomerType = (
    "columns": (
        "id": c_number(True, "customer type value; 1 = wholesale, 2 = retail; PK"),
        "description": c_varchar(200, "customer type description"),
    ),
    "primary_key": ("name": "pk_customer_type", "columns": "id"),
    "indexes": (
        # Oracle also needs an index to match the PK constraint
        "driver": (
            "oracle": (
                "pk_customer_type": ("columns": ("id"), "unique": True),
            ),
        ),
    ),
);
```

And then a more complex table with triggers with a foreign constraint on `customer_type`:
```Perl
# customers table
const T_Customers = (
    "columns": (
        "id": c_number(True, "customer ID number; PK") + (
            # this column is normally populated from a sequence by a trigger, but mysql
            # enforces not null constraints before "before insert" triggers are fired, so
            # we can't use our emulated sequences on mysql with a not null constraint on this
            # column, also since this column is a part of the primary key for this table,
            # we can't leave it nullable, so we use auto_increment
            "driver": ("mysql": ("native_type": "bigint", "unsigned": True, "auto_increment": True, /*"size": NOTHING*/)),
        ),
        "customer_type": c_number(True, "customer type ID, FK to customer_type"),
        "name": c_varchar(120, True, "customer name"),
        "created": c_timestamp(True, "creation date/time") + (
            # this column is populated by a trigger, but mysql enforces not null
            # constraints before "before insert" triggers are fired, so for mysql only
            # this column must be nullable
            "driver": ("mysql": ("notnull": False)),
        ),
        "modified": c_timestamp("modified date/time"),
    ),
    "primary_key": ("name": "pk_customers", "columns": "id"),
    "indexes": (
        "sk_customers_name": ("columns": "name"),
        # Oracle also needs an index to match the PK constraint
        "driver": (
            "oracle": (
                "pk_customers": ("columns": ("id"), "unique": True),
            ),
        ),
    ),
    # define our constraint on the customer_type table
    "foreign_constraints": (
        "fk_cust_cust_type": ("columns": "customer_type", "table": "customer_type", "target_columns": "id"),
    ),
    # DB-specific trigger code
    "driver": (
        "pgsql": (
            "functions": (
                "trig_customers()": "returns trigger language plpgsql as $function$
begin
  if (tg_op = 'INSERT') then
    if new.created is null then
      select current_timestamp into new.created;
    end if;
  end if;
  if new.modified is null  then
    select current_timestamp into new.modified;
  end if;
  return new;
end;
$function$", #",
            ),
        ),
    ),
    "triggers": (
        "driver": (
            "oracle": (
                "trig_customers": "BEFORE INSERT OR UPDATE ON customers
REFERENCING NEW AS NEW OLD AS OLD
FOR EACH ROW
begin
  if inserting then
    if :new.id is null then
      select seq_customers.nextval into :new.id from dual;
    end if;
    if :new.created is null then
      :new.created := sysdate;
    end if;
  end if;
  --
  if :new.modified is null or :new.modified = :old.modified then
    :new.modified := sysdate;
  end if;
end;",
            ),
            "pgsql": (
                "trig_customers": "before insert or update on customers for each row execute procedure trig_customers()",
            ),
            "mysql": (
                "trig_customers_insert": "before insert on customers for each row
begin
  if new.created is null then
    set new.created = now();
  end if;
  if new.modified is null then
    set new.modified = now();
  end if;
end",
                "trig_customers_update": "before update on customers for each row
begin
  if new.modified is null or new.modified = old.modified then
    set new.modified = now();
  end if;
end",
            ),
        ),
    ),
);
```
