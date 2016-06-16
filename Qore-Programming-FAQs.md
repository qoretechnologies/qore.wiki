**Qore Programming FAQs**

# SqlUtil FAQs

## How do I generate a query that returns immediately as soon as a single row is found using SqlUtil?

Sometimes you just need to find if there is at least one row matching some given select criteria and return immediately.  [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) will generate such SQL for you if you use the [AbstractTable::findSingle()](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html#a5db95dc3c4ec5b1e8da74a1c964c023f) method or the ["limit"](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_limit) [select option](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_hash) with methods that take a select option hash (see the previous link for a list of such methods).

For example:
```Perl
const SelectCond = (
    "message_type": "PO_INTERNAL_REQ",
    "status": 'N',
);

Table table(ds, "h3g_it_req_trx");
# set to True if there is at least one row matching the SelectCond criteria
bool has_data = exists table.findSingle(SelectCond);
```

and:
```Perl
const SelectHash = (
    "where": (
        "message_type": "PO_INTERNAL_REQ",
        "status": 'N',
    ),
    "limit": 1,
);

Table table(ds, "h3g_it_req_trx");
# set to True if there is at least one row matching the SelectCond criteria
bool has_data = exists table.selectRow(SelectHash);
```

> **Note**: you can log the SQL generated with [AbstractTable::selectRow()](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html#ae7f9a4c3819b615dee86d06d4c8c8fb4) as follows:
> ```Perl
> string sql;
> bool has_data = exists table.selectRow(SelectHash, \sql);
> printf("sql: %y, has_data: %y\n", sql, has_data);
> ```

> **See also**: 
> * [SqlUtil: find a single row](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#find_single_row)
> * [SqlUtil: "limit" option](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_limit
)
