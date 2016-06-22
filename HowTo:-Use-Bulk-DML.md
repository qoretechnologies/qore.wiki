**HowTo: Use Bulk DML**

_**WIP**_

*Bulk DML* is a feature of Qore where the data for multiple SQL commands is sent in a single round trip to the database server, which allows for much faster and more efficient processing of large amounts of SQL data.

# Inserting, Upserting, and Updating

To write data to a database using bulk DML, the easiest way is to use the [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) module.

With [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html), the constructor of the object will be set up taking an [AbstractTable](https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_abstract_table.html) or [Table]( https://docs.qore.org/current/modules/SqlUtil/html/class_sql_util_1_1_table.html) argument for the target table for the SQL operation.

[BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) uses [SqlUtil](https://docs.qore.org/current/modules/SqlUtil/html/index.html) to generate its SQL; also for this reason [bind by value](https://docs.qore.org/current/lang/html/class_qore_1_1_s_q_l_1_1_datasource.html#sql_binding) is used in all cases when using [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) operations.

Then data will be queued by calling [AbstractBulkOperation::queueData()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#a73eb495bcdbef0b6356f986afc8f5817); the object itself will flush the data to the DB when the number of rows queued reaches the `block_size` limit (default: `1000`).

Before committing, it's necessary to call [AbstractBulkOperation::flush()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#aa5133bd6294e0681f967265a9b6801d0) and before rolling back, you should call [AbstractBulkOperation::discard()](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_abstract_bulk_operation.html#aefaa7c416488d843e4961a766dbab4bc) or extraneous exceptions will be raised.  See the following sections for examples.

> **Note**: there should be only one commit or rollback per transaction, but each [BulkSqlUtil](https://docs.qore.org/current/modules/BulkSqlUtil/html/index.html) operation object should be flush()ed or discard()ed separately before the transaction is committed or rolled back.

## Inserting Data Using [BulkInsertOperation](https://docs.qore.org/current/modules/BulkSqlUtil/html/class_bulk_sql_util_1_1_bulk_insert_operation.html#details)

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
