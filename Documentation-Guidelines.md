**Documentation Guidelines**

# Overview

Qore uses doxygen for documentation (include reference to doxygen overview here).

# API Documentation Standards

## Function and Method Documentation

### Use Understandable Variable Names

> **Motivation**: Documentation Usability

Use understandable variable names like `file_name` and `encoding` instead of abbreviations like `f` and `e` - consider the following example:

**correct**:
```
#! method to scan a file for something
/** @param file_name the input file path
    @param encoding the optional character encoding for the file
*/
sub scan_file(string file_name, *string encoding) {
}
```

**incorrect**:
```
#! method to scan a file for something
/** @param f the input file path
    @param e the optional character encoding for the file
*/
sub scan_file(string f, *string e) {
}
```

### Document All Parameters, Return Values, Exceptions, and Side Effects

> **Motivation**: Documentation Usability

The following must be documented in every case:
* parameters
* return value
* exceptions (at least the `err` strings)
* side effects

If updating an existing module for the first time after a public release, do not forget to update the module's version.

### Include Examples for Non-Trivial APIs

> **Motivation**: Documentation Usability

Ideally include a useful example if the API is of moderate complexity or higher.

### Update the Release Notes

> **Motivation**: Documentation Usability

Do not forget to update the release notes as well for the version containing the new API.

### Include the `@since` Tag

> **Motivation**: Documentation Usability

Also include the `@since` doxygen tag if adding a new API to an existing module or API set.