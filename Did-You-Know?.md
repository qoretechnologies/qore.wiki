**Did You Know?**: (*Hopefully*) Useful Information about Programming in Qore

### You can specify a literal [relative date/time value (duration)](https://docs.qore.org/current/lang/html/basic_data_types.html#relative_dates) directly in your code with two different syntax options.

Short Form Example:
```Perl
# 2 minutes, 30 seconds, and 250 ms
const Delta = 2m + 30s + 250ms;
```

Extended [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) Examples:
```Perl
# 3 days, 21 hours, and 551 microseconds
const Delta1 = P3DT21H551u;
# 1 year, 3 months, and 4 seconds
const Delta2 = P0001-03-00T00:00:04;
```

> **See also**: [HowTo: Generate a relative date/time value from an expression](https://github.com/qorelanguage/qore/wiki/Qore-Programming-FAQs#how-do-i-generate-a-relative-datetime-value-duration-from-an-expression-at-runtime)

### You can use the [timeout](https://docs.qore.org/current/lang/html/data_type_declarations.html#timeout_type) type declaration for timeout arguments

["timeout"](https://docs.qore.org/current/lang/html/data_type_declarations.html#timeout_type) will give you an integer in milliseconds for use as a timeout argument.  

["timeout"](https://docs.qore.org/current/lang/html/data_type_declarations.html#timeout_type) handles input values as follows depending on their type:
* [relative date/time values (duration)](https://docs.qore.org/current/lang/html/basic_data_types.html#relative_dates): are converted to an integer value in milliseconds
* [absolute date/time values](https://docs.qore.org/current/lang/html/basic_data_types.html#absolute_dates): (ex: `2016-07-01T15:32:22.357Z`) an integer value in milliseconds will be calculated for future dates as the difference between the given date and the current date/time (as with [now_ms()](https://docs.qore.org/current/lang/html/group__date__and__time__functions.html#ga4916588a63c91c6632ce877ec1d6cc1b)).  If the date/time value is in the past, then `0` is returned.  You may never need this, but it will still work :)
* integers: are assumed to be literal values already in milliseconds.

For example:
```Perl
sub wait_for_event(timeout to = 1250ms) {
    if (cond.wait(mutex, to))
        throw "WAIT-TIMEOUT", sprintf("timed out waiting %d ms on event", to);
}

```
