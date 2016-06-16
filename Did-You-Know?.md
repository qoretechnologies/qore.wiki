**Did You Know?**: (Hopefully) Useful Information about Programming in Qore

### You can specify a literal [relative date/time value (duration)](https://docs.qore.org/current/lang/html/basic_data_types.html#relative_dates) directly in your code with two different syntax options.

Short Form Example:
```Perl
# 2 minutes, 30 seconds, and 250 ms
const Delta = 2m + 30s + 250ms;
```

ISO-8601 Examples:
```Perl
# 3 days, 21 hours, and 551 microseconds
const Delta1 = P3DT21H551u;
# 1 year, 3 months, and 4 seconds
const Delta2 = P0001-03-00T00:00:04;
```

> **See also**: [HowTo: Generate a relative date/time value from an expression](https://github.com/qorelanguage/qore/wiki/Qore-Programming-FAQs#how-do-i-generate-a-relative-datetime-value-duration-from-an-expression-at-runtime)
