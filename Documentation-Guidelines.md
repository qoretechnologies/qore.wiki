**Documentation Guidelines**

# Overview

Qore uses doxygen for documentation (include reference to doxygen overview here).

# General Documentation Standards

## Use Clear, Simple  English Language

> **Motivation**: Documentation Usability

Keep your language as simple and clear as possible even when documenting complex topics.  When documenting code, examples with outputs are invaluable.

## Use Cross-References

> **Motivation**: Documentation Usability

In doxygen docs, include links to related topics to enable users to find as much relevant information as possible from the current context.  Always link to APIs directly instead of referencing them by name only.

**correct**:
```
By calling @ref Util::normalize_dir(), the path can be normalized to a format suitable for display to the user.
```

**incorrect**:
```
By calling \c normalize_dir(), the path can be normalized to a format suitable for display to the user.
```

> Adding cross-references to otherwise well-written documentation dramatically increases the usability of the documentation.

## Build and Check Output

> **Motivation**: Documentation Usability

Make sure that there are no warnings in the doxygen output.  Read and review the documentation produced to check for errors.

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
* **parameters**: if a parameter is complex (ex: a hash taking a set of options), list all possible options in the function or method documentation text or include a link to the documentation - keep in mind that a developer will often search for a function or method name and expect to find all relevant information about the function or method in the function or method docs
* **return values**: all possible return values (or return value possibilities) should be documented along with the conditions required to return them
* **exceptions**: at least the `err` strings must be documented with a brief description of the exception
* **side effects**: including notes about exception safety or resources used

### Increment Module Version Strings for New Releases

> **Motivation**: Documentation Usability

If updating an existing module for the first time after a public release, do not forget to increment the module's version for the upcoming release.

### Include Examples for Non-Trivial APIs

> **Motivation**: Documentation Usability

Ideally include a useful example if the API is of moderate complexity or higher.

### It's is OK to Repeat Yourself

> **Motivation**: Documentation Usability

Repetition is good when covering important elements of complex APIs.  For example, if there are complex relationships between APIs, making a single example using all of the APIs together (ideally with some simple comments in the example code) allows you to reuse the same example in all of the APIs referenced.

Additionally, this example can also be repeated at a higher level (for example, a section outlining the API from a high level).

For example:
```
# single commit and rollback
on_success ds.commit();
on_error ds.rollback();
{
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

The above example code could be repeated for the `flush()`, `discard()`, and `queueData()` methods of the given class.

### Update the Release Notes

> **Motivation**: Documentation Usability

Do not forget to update the release notes as well for the version containing the new API.  For example, if a new function is implemented, include a note about the new function in the release notes.

### Include the `@since` Tag

> **Motivation**: Documentation Usability

Also include the `@since` doxygen tag if adding a new API to an existing (already released) module or API set.  It is very valuable to existing users to know when new APIs were implemented.