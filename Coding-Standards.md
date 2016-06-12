**Coding Standards**

# Indentation

New blocks (or offsets in a multi-line statement) should be indented by 4 spaces.

No tabs should be used - programmers must ensure that tab generation is turned off in their editors; indentation must be made with spaces.

# Bracketing

Curly brackets starting a new code block should appear on the same line as the code that starts the block.

# Commenting and Documentation

## Comments

Appropriate comments should be used to make the code clear, particularly regarding complex regular expressions (that have justifiably earned a "write-only" reputation) and complex `map` expressions, etc.

## Documentation

**WIP - please ignore for now**

Qore uses doxygen for documentation, so technical documentation can be placed with the code being documented.

* Each function, class, method, or public attribute should include comments about its meaning and usage
* Return and parameter types should be declared for all code that is used by others as well

For example:

```python
%new-style
%require-types
%strict-args
%enable-all-warnings

# this function processes the string argument and returns an integer code
int sub my_function(string string) {
    if (string == "ABC")
        return 50;

    printf("something else: %y\n", string);
    return 20;
}
```

# Parse Options

See [[Parse Options|https://github.com/qorelanguage/qore/wiki/DevelopmentGuidelines#parse-options]]
