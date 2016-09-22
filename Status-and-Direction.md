# Goals for the Next Release
*As of 2016-09-22*: Qore 0.8.13 is in progress:
* [issue 1179](https://github.com/qorelanguage/qore/issues/1179): support for enforcing strong encapsulation has been implemented (`%strong-encapsulation` or `PO_STRONG_ENCAPSULATION` along with truly private class member/method declarations)
* [issue 1025](https://github.com/qorelanguage/qore/issues/1025): lazy evaluation of functional and list-processing operators implemented ([feature/1025_lazy_functional_operators](https://github.com/qorelanguage/qore/tree/feature/1025_lazy_functional_operators))
* [issue 869](https://github.com/qorelanguage/qore/issues/869): input and output stream APIs, providing a much better basis for the efficient piecewise processing of small or potentially very large amounts of data; the issue is still open but the basic functionality has now been merged and is functional; work will continue to refine the functionality and integrate it all over the language as well as binary and user modules
* [issue 994](https://github.com/qorelanguage/qore/issues/994): Qore 0.8.13 requires a [C++11](https://en.wikipedia.org/wiki/C%2B%2B11) compiler to build (already merged to develop)
* [issues: milestone 0.8.13](https://github.com/qorelanguage/qore/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.8.13)
* Otherwise the development focus for the next release is to be defined, but will likely be low- or medium-level infrastructure supporting high-level load sharing & failover functionality, distributed processing ("cloud"-type functionality) in applications written in Qore
* as usual, bug fixing takes the top priority

# Long-Term Status and Direction

Qore is currently in a transition phase.  Originally Qore was a purely weakly-typed interpreted language with a simplified Perl5-like syntax.  Currently Qore is evolving in the direction of being a strongly-typed language with ["new-style"](https://docs.qore.org/current/lang/html/parse_directives.html#new-style) syntax without `$` characters for variables, object members, and method calls.

In the beginning, Qore's syntax and "standard library" design was not very well thought through or well defined, now there is an active [compiler project](https://github.com/qorelanguage/qore-llvm), and a more rigorous definition of the parser and overall language semantics is being driven by this project, as well as a more consistent "standard library" of functions, classes, and supporting functionality in modules. 

The future compiler will support a subset of current Qore's syntactical range; the current subset is defined as:
* [%new-style](https://docs.qore.org/current/lang/html/parse_directives.html#new-style)
* [%strict-args](https://docs.qore.org/current/lang/html/parse_directives.html#strict-args)
* [%require-types](https://docs.qore.org/current/lang/html/parse_directives.html#require-types)
* `%strict-types` (not yet implemented; see [[New type system]] for info)

Additionally potential compatibility issues with the compiler are being tracked with the `llvm-compat` label: https://github.com/qorelanguage/qore/issues?q=is%3Aissue+is%3Aopen+label%3Allvm-compat

Informally the original (current) interpreted and dynamically-typed version "soft qore", while the target feature set with the not-yet-developed `%strict-types` directive is "hard qore".

[Version 0.8.12](https://github.com/qorelanguage/qore/releases/tag/release-0.8.12) takes a major step in this direction; at least one more Soft Qore release will most likely happen before all elements of Hard Qore are in place.



