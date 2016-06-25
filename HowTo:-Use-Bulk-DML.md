**HowTo: Use Bulk DML**

*Bulk DML* is a feature of Qore where the data for multiple SQL commands is sent in a single API command to the database server, which allows for much faster and more efficient processing of large amounts of SQL data.  This is normally done in blocks of row data; the default block size is `1000`, meaning that 1000 rows of data are sent in each block in a single API operation.

# Inserting, Upserting, and Updating

To write data to a database using bulk DML, the easiest way is to use the [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) module.

With [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html), the constructor of the object will be set up taking an [AbstractTable](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html) or [Table]( https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_table.html) argument for the target table for the SQL operation.

[BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) uses [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) to generate its SQL; also for this reason [bind by value](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_datasource.html#sql_binding) is used in all cases when using [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) operations.

Then data will be queued by calling [AbstractBulkOperation::queueData()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#a73eb495bcdbef0b6356f986afc8f5817); the object itself will flush the data to the DB when the number of rows queued reaches the `block_size` limit (default: `1000`).

Before committing, it's necessary to call [AbstractBulkOperation::flush()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#aa5133bd6294e0681f967265a9b6801d0) and before rolling back, you should call [AbstractBulkOperation::discard()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#aefaa7c416488d843e4961a766dbab4bc) or extraneous exceptions will be raised.  See the following sections for examples.

> **Note**: there should be only one commit or rollback per transaction, but each [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) operation object should be flush()ed or discard()ed separately before the transaction is committed or rolled back.

## Inserting Data Using Bulk DML with [BulkInsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#details)

[BulkInsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#details) provides a simple API for inserting large amounts of data using bulk DML; that is; the data for multiple rows will be sent in one round trip to the server for insertion.

The following is an example of [BulkInsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#details) usage:

```Perl
# single commit and rollback
on_success ds.commit();
on_error ds.rollback();
{
    BulkInsertOperation op1(table1);
    BulkInsertOperation op2(table2);

    # each operation needs to be flushed or discarded individually
    on_success {
        op1.flush();
        op2.flush();
    }
    on_error {
        op1.discard();
        op2.discard();
    }

    # data is queued and flushed automatically when the buffer is full
    map op1.queueData($1), data1.iterator();
    map op2.queueData($1), data2.iterator();
}
```

You can also use [SqlUtil insert operator functions](https://docs.qore.org/current/modules/SqlUtil/html/group__sql__iop__funcs.html) with [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html), for example, to insert row data from a particular DB sequence.

You can also retrieve the sequence values inserted; the insertion of the sequences and the retrieval also uses bulk DML, so everything happens in one server API command even with this more complex scenario.

The `rowcode` option can be set to a callable value in the [BulkInsertOperation::constructor()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#ab37e31e295044bd46a1134d523af027c); if set, this [closure](
https://docs.qore.org/current/lang/html/expressions.html#closure) or [call reference](https://docs.qore.org/current/lang/html/expressions.html#call_reference) will be called with a hash argument representing each row inserted including output values.  If the `block_size` is `1000` (the default), and 1000 rows were inserted, then this callable value will be called 1000 times for each row inserted.

Consider the following example:
```Perl
# input data; iterator returns a hash with each getValue() call
AbstractIterator i = get_iterator();

# list of data inserted
list l = ();

# single commit and rollback
on_error ds.rollback();
on_success ds.commit();
{
    # prepare our callback to save the actual row data inserted including the "id" value
    # which was populated from a sequence to the list "l"
    code rowcode = sub (hash h) { l += h; };

    BulkInsertOperation ins(table, ("rowcode": rowcode));
    # in case of an exception, we need to flush the buffer before the object is destroyed
    # to avoid extraneous exceptions
    on_error ins.discard();
    # before we commit, we have to ensure we flush the buffer, or we risk committing a 
    # partial transaction and having the BulkInsertOperation's destructor() throw an
    # exception due to unflushed data being left in the buffer
    on_success ins.flush();

    map ins.queueData($1 + ("id": iop_seq("message_id_s"))), i;
}
```

In the code above, the output of each insert, including the `id` column with values assigned from a DB sequence, will be appended to the list `l` by the `rowcode` post-bulk-insert closure.

## Upserting Data Using Bulk DML with [BulkUpsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html#details)

*Upserting* means performing an [SQL merge operation](https://en.wikipedia.org/wiki/Merge_(SQL)) on a target table, which is an atomic operation performing either an insert or an update depending on if the unique key values used for the upsert are already present in the table or not.

By using bulk DML with upserting, you can perform efficient high-volume database synchronization for inserts and updates in foreign databases; note that by using the [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html), which is based on [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) (which provides a DB-independent layer for SQL operations), you can synchronize table data between different database types (ex: Oracle -> MS SQL Server, PostgreSQL -> MySQL, etc).

Use [BulkUpsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html#details) to perform efficient upserts of large volumes of data with bulk DML.  This class is used like [BulkInsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#details), in the sense that the [constructor](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html#a0bf15cb6083b6f3ff4ce2ae26ac3cc12) takes an [AbstractTable](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html) or [Table]( https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_table.html) argument specifying the target table for the SQL merge operation.

Another important argument for [BulkUpsertOperation::constructor()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html#a0bf15cb6083b6f3ff4ce2ae26ac3cc12) is the `upsert_strategy` option in the option hash argument.  Normally using [AbstractTable::UpsertAuto](https://docs.qore.org/current/modules/SqlUtil/html/group__upsert__options.html#ga9f94dfc99dd770aa52a6bf211afa2877) (the default value) is the best choice; different DB-specific implementations will use optimized code for this option, which will result in the best possible performance with bulk DML.  For example, [OracleSqlUtil](https://docs.qore.org/current/modules/OracleSqlUtil/html/index.html) and [FreetdsSqlUtil](https://docs.qore.org/current/modules/FreetdsSqlUtil/html/index.html) (for MS SQL Server) will generate SQL with a single optimized SQL `merge` statement with this option.

Example code looks as follows:
```Perl
# single commit and rollback
on_success ds.commit();
on_error ds.rollback();
{
    BulkUpsertOperation op1(table1);
    BulkUpsertOperation op2(table2);

    # each operation needs to be flushed or discarded individually
    on_success {
        op1.flush();
        op2.flush();
    }
    on_error {
        op1.discard();
        op2.discard();
    }

    # data is queued and flushed automatically when the buffer is full
    map op1.queueData($1), data1.iterator();
    map op2.queueData($1), data2.iterator();
}
```

## Updating Data Using Bulk DML with [BulkUpsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html)

To perform bulk DML updates using [BulkUpsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html), use [AbstractTable::UpsertUpdateOnly](https://docs.qore.org/current/modules/SqlUtil/html/group__upsert__options.html#ga5f828fd7c1b0f4f2ae5466f945240025) as the value to the `upsert_strategy` option hash key (see the preceding section for more information about the [BulkUpsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_upsert_operation.html) class).

For example:
```Perl
AbstractIterator i = get_iterator();

# single commit and rollback
on_error ds.rollback();
on_success ds.commit();
{
    BulkUpsertOperation upsert(table, ("upsert_strategy": AbstractTable::UpsertUpdateOnly));
    # in case of an exception, we need to flush the buffer before the object is destroyed
    # to avoid extraneous exceptions
    on_error ins.discard();
    # before we commit, we have to ensure we flush the buffer, or we risk committing a 
    # partial transaction and having the BulkInsertOperation's destructor() throw an
    # exception due to unflushed data being left in the buffer
    on_success ins.flush();

    map upsert.queueData($1), i;
}
```

> *Note*: there are some caveats about this:
> 
> 0. Upsert functionality in [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) does not allow for the unique index to be specified or even chosen depending on the data to be upserted.  If there are multiple unique keys, and the key automatically chosen by the upsert logic does not support the upsert data given, then an exception will be raised (see [issue 1015](https://github.com/qorelanguage/qore/issues/1015))
> 0. If the values in the unique key used for the upsert do not exist in the table, then no feedback is reported for the case when no data is upserted
> 0. Currently only the [oracle driver](https://docs.qore.org/modules/oracle/current/oracle/html/index.html) supports bulk DML; for all other drivers, bulk DML functionality is emulated by issuing separate commands for each SQL statement; see:
>   * [issue 1016](https://github.com/qorelanguage/qore/issues/1016)
>   * [issue 1017](https://github.com/qorelanguage/qore/issues/1017)

# Selecting

The most efficient way to use bulk DML with selecting is by using [SQLStatement::fetchRows()](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_s_q_l_statement.html#a204d8637dc5c072ad5e54d6063c25415).   This allows for selected rows to be fetched from the database server with the row block size given in the [SQLStatement::fetchRows()](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_s_q_l_statement.html#a204d8637dc5c072ad5e54d6063c25415) call in a single DB operation.  Additionally, the "hash of lists" format (hash keys are column names, values are lists of row values for that column) is the most efficient memory representation for SQL data.

You can also use [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) to acquire an [SQLStatement](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_s_q_l_statement.html) object as in the following example:
```Perl
# get a select iterator from the source table
hash sh = (
    "columns": ("id", "name", "amount"),
    "where": ("type": current_type, "amount": op_ge(100)),
);
string sql;
SQLStatement stmt = source_table.getRowIterator(sh, \sql);
if (opt.verbose)
    printf("SQL: %y\n", sql);

# even though we only select from the SQLStatement, we have to release the transaction lock when we're done
on_error source_table.rollback();
on_success source_table.commit();

# do a "bulk upsert" in the target table from the filtered source table
BulkUpsertOperation upsert(target_table);

on_error {
    target_table.discard();
    target_table.rollback();
}
on_success {
    target_table.flush();
    target_table.commit();
}

# use a block size of 1000 to select the source data
while (*hash h = stmt.fetchColumns(1000)) {
    map upsert.queueData($1), h.contextIterator();
}
```

