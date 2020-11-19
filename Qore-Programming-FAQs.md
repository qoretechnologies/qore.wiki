**FAQs**

> **Note**: Code examples here assume the [recommended parse options](https://github.com/qorelanguage/qore/wiki/DevelopmentGuidelines#parse-options).

# General Qore Programming FAQs

## How can I evaluate Qore code from the command-line?

Use the `-X` option (or `-nX` for `%new-style`) to evaluate and expression and then display the output as follows:
```Shell
prompt$ qore -nX '2016-07-01T15:32:22.357Z'
2016-07-01 15:32:22.357000 Fri Z (UTC)
prompt$ qore -lUtil -nX 'get_random_string()'
"STU6q5mjxnSYnIz"
prompt$ qore -lUtil -nX 'get_random_string(50, 4)'
"OeMd{cT,iaxi4!r-Y2a-X0viAv<<18&+ORZy8c6C;|H<H0s(#T"
```

Or a more complicated expression:
```Shell
prompt$ qore -lSqlUtil -nX 'map $1.name, (new Table("pgsql:omquser/omquser@omquser", "vine_object")).describe().iterator()'
list: (5 elements)
  [0]="id"
  [1]="name"
  [2]="typeid"
  [3]="created"
  [4]="modified"
```

To evaluate a statement or series of statements on the command-line, use `-e` (or `-ne` for `%new-style`) as in the following example: 
```Shell
prompt$ qore -l SqlUtil -ne 'Table t("pgsql:omquser/omquser@omquser", "vine_object"); printf("%y\n", t.selectRow(("columns": cop_count())));'
{count: 45}
```

## How can I output / log a complex data structure (hash / list / etc)?

Use the `%y` (single-line YAML-like format) or `%N` (multi-line "node" format) [string format placeholders](https://docs.qore.org/current/lang/html/group__string__functions.html#string_formatting) with [printf()](https://docs.qore.org/current/lang/html/group__string__functions.html#ga32070517a9f8a70a32ef48f83a6f128e), [sprintf()](https://docs.qore.org/current/lang/html/group__string__functions.html#ga7a74be141f814ef286046c367b21091c), or related functions.

For example:
```
prompt$ qore -nX 'sprintf("%y", {"a": 1, "b": ("two", "three")})'
"{a: 1, b: [\"two\", \"three\"]}"
```

## How do I generate a relative date/time value (duration) from an expression at runtime?

Use one of the following functions:
* [microseconds()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga5ecb2657b5cc84fc2f16ae1a4cc3fae7)
* [milliseconds()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#gac8e561799a9f873502e161695670c06d)
* [seconds()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga19566ff46f3818f4554c73ba145fd8e1)
* [minutes()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga4d6d3d90deac1387573033793c668586)
* [hours()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#gab342176f1a1c5ac93fbf18faeda3e943)
* [days()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga0f5bfff6ce4b534b1c3a6c5357b1377a)
* [months()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#gacf1db8004f38d76ad6028855f36772ce)
* [years()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga71eac87de4a337ec7d6dc6456d86d8c4)

For example:
```Perl
# returns a delta based on the argument as a number of 15 minute quanta
date sub get_delta(int i) {
    return minutes(i * 15);
}
```

> **See also**: [Relative Dates](https://docs.qore.org/current/lang/html/basic_data_types.html#relative_dates)

## How do I get a date/time value with the time value all zeros?

Use [&lt;date&gt;::midnight()](https://docs.qore.org/current/lang/html/class_qore_1_1zzz8datezzz9.html#a1946f38ad9528c2e80552b8e2bc39f62): `now().midnight()`

For example:
```Shell
prompt% qore -X 'now().midnight()'
2016-06-16 00:00:00.000000 Thu +02:00 (CEST)
prompt% qore -X 'now_utc().midnight()'
2016-06-16 00:00:00.000000 Thu Z (UTC)
prompt% qore -X '(new TimeZone("America/Chicago")).date(now()).midnight()'
2016-06-16 00:00:00.000000 Thu -05:00 (CDT)
```

# SQL and Database FAQs

## How can I dump a table's DDL on the command-line?

The [sqlutil](https://github.com/qorelanguage/qore/blob/develop/examples/sqlutil) example program can be used to dump table DDL (as well as DDL for other objects).  This program uses the [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) module for its functionality.

For example:
```Shell
prompt$ sqlutil pgsql:staging/staging@staging -t gsi_uom
-- DDL of tables gsi_uom
create table gsi_uom (
  id numeric not null,
  uom_code varchar(3) not null,
...
```

To list tables, try:
```Shell
prompt$ sqlutil pgsql:staging/staging@staging -L
gsi_brep_trans                 tables
gsi_brep_trans2                tables
gsi_business_processes         tables
gsi_business_sub_processes     tables
...
```

You can also synchronize table data structures and data from one database to another using [sqlutil](https://github.com/qorelanguage/qore/blob/develop/examples/sqlutil); type `sqlutil -h` for more information.

## How do I generate a query that returns immediately as soon as a single row is found using SqlUtil?

Sometimes you just need to find if there is at least one row matching some given select criteria and return immediately.  [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) will generate such SQL for you if you use the [AbstractTable::findSingle()](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html#a5db95dc3c4ec5b1e8da74a1c964c023f) method or the ["limit"](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_limit) [select option](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_hash) with methods that take a select option hash (see the previous link for a list of such methods).

For example:
```Perl
const SelectCond = {
    "message_type": "PO_INTERNAL_REQ",
    "status": 'N',
};

Table table(ds, "h3g_it_req_trx");
# set to True if there is at least one row matching the SelectCond criteria
bool has_data = exists table.findSingle(SelectCond);
```

and:
```Perl
const SelectHash = {
    "where": {
        "message_type": "PO_INTERNAL_REQ",
        "status": 'N',
    },
    "limit": 1,
};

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
> with the `oracle` driver with an Oracle 12c DB, the SQL generated would look like:
> ```SQL
> select * from staging.h3g_it_brep_trans where message_type = %v and status = %v fetch next %v rows only
> ```
> with the `freetds` driver and an MS SQL Server DB, the SQL generated would look like:
> ```SQL
> select top 1 * from dbo.h3g_it_brep_trans where message_type = %v and status = %v
> ```
> (the `%v` characters in the generated SQL examples above are [bind by value placeholders](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_datasource.html#sql_binding))

> **See also**: 
> * [SqlUtil: find a single row](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#find_single_row)
> * [SqlUtil: "limit" option](https://docs.qore.org/current/modules/SqlUtil/html/sql_operations.html#select_option_limit
)
