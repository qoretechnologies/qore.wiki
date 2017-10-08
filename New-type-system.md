:bangbang: The qore-llvm project is currently dormant, but the complex type system documented here has been mostly implemented in [Qore 0.8.13](https://github.com/qorelanguage/qore/releases/tag/release-0.8.13).   This page is not current and should not be used as a reference; it will stay for possible future use.

---

This page describes the design of a future version of qore with emphasis on _static typing_. In statically-typed languages, the type of every variable and every expression is known at compile time. The main motivation for static typing is to discover more errors at compile type and also generation of efficient code.

Some of the properties described here are in contrast with current design of qore. They will have to be dealt with in some way &ndash; for now, they are just marked with :bangbang:.

This is work in progress.


## Primitive types

### `int`
A signed integer value in the range -2<sup>63</sup> &ndash; 2<sup>63</sup>-1.
```
int i = 4;
```

:bangbang: [Cannot be `Nothing`][], default value is `0`.

Has [value semantics][].

Implementation detail: is not heap-allocated and can be passed in 64-bit registers.


### `float`
A 64-bit [Double-precision floating-point](https://en.wikipedia.org/wiki/Double-precision_floating-point_format).
```
float f = 3.14;
```

:bangbang: [Cannot be `Nothing`][], default value is `0.0`.

Has [value semantics][].

Implementation detail: is not heap-allocated and can be passed in 64-bit registers.


### `bool`
A boolean value: `True` or `False`.
```
bool b = True;
```

:bangbang: [Cannot be `Nothing`][], default value is `False`.

Has [value semantics][].

Implementation detail: is not heap-allocated and can be passed in 64-bit registers.


## Built-in types

### `string`
A (possibly empty) sequence of characters with encoding. **TODO clarify multibyte characters**
```
string s = "Hello, world!";
```

:bangbang: [Cannot be `Nothing`][], default value is an empty string `""`.

Has [value semantics][].

Implementation detail: variables hold a pointer to a heap-allocated object.

**TODO `number` `date` `binary`**


## Derived types

### Arrays (lists)
Arrays allow access using an index in O(1) and other operations in O(n). Array indices are zero based.
```
list<int> intArray = (4, 5, 6);
```

:bangbang: [Cannot be `Nothing`][], default value is an empty array `()`.

Has [value semantics][].

Implementation detail: variables hold a pointer to a heap-allocated object.

#### Operations

Using square brackets for accessing the array has the semantics as follows:

For an array variable named `V` with size `n`, the expression `V[i]` means the following:

.        |      i &lt; 0        |0 &le; i &lt; n                                                  |i &ge; n
---------|----------------------|-----------------------------------------------------------------|-----------------------------------
`x=V[i];`|runtime&nbsp;exception|the value of the i<sup>th</sup> element of `V` is assigned to `x`|runtime exception :bangbang: (current qore sets `x` to `Nothing`)
`V[i]=x;`|runtime&nbsp;exception|the i<sup>th</sup> element of `V` is set to the value of `x`     |runtime exception :bangbang: (current qore sets the i<sup>th</sup> element of `V` to the value of `x`, other new elements are set `Nothing`)

#### Multidimensional arrays
```
list<list<string>> x = 
  (
    ("a", "b"), 
    ("c",),
    ("d", "e", "f", "g")
  );
```
Implementation detail: N-dimensional array is implemented as an array of references to (N-1)-dimensional arrays.

### Hashes
Hashes allow access using a key. **TODO time and space complexity, iteration order, key type requirements - for now only strings can be used for keys**
```
hash<string, int> stringToIntMap = {"a": 1, "x": 123};
```

:bangbang: [Cannot be `Nothing`][], default value is an empty hash `{}`.

Has [value semantics][].

#### Operations

For a hash variable named `V` and a key `k`, the expression `V{k}` means the following:

.        |V.hasKey(k) is True                                                                                             |V.hasKey(k) is False
---------|----------------------------------------------------------------------------------------------------------------|--------------------
`x=V{k};`|the value of the element of `V` with key `k` is assigned to `x`                                                 |runtime exception :bangbang: (current qore sets `x` to `Nothing`)
`V{k}=x;`|the value of the element of `V` with key `k` is replaced with the value of `x`, the iteration order is unchanged|the value of the element of `V` with key `k` is set to the value of `x`, `k` will be the last key when the hash is iterated


### Optional types
Prefixing a type with an asterisk makes the values optional by allowing such variables to contain Nothing, which also becomes the default value.
```
*int x;           # optional integer, initialized to Nothing
list<int> l1;     # list of integers, initialized to an empty list
list<*int> l2;    # list of optional integers, initialized to an empty list
*list<int> l3;    # optional list of integers, initialized to Nothing

if (x == Nothing) {}   # True
x = 5;                 # ok, 5 is assigned to x
delete x;              # x becomes Nothing

l1 = (3, 4);           # ok
l1 = (3, Nothing);     # compile-time error, l1 does not accept Nothing
l1 += x;               # compile-time error, x might be Nothing which is not allowed in l1
# ^^^ Fanda: IMO this should not be a compile-time error...
# Instead, there should be a run-time check which would do the assignment
# if x was an integer or throw an exception if it was NOTHING.

l2 = (3, 4);           # ok
l2 = (3, Nothing);     # ok, l2.size() == 2
l2 += x;               # ok, l2 == (3, Nothing, Nothing)
delete l2;             # l2 becomes an empty list

l3 = (3, 4);           # ok
delete l3;             # l3 becomes Nothing
l3 += 4;               # throws an exception since l3 is Nothing
```

### References
For any non-reference type `T`, `reference<T>` is a reference to `T`.
```
int i = 8;
reference<int> r \= \i;
print(r);			   # 8
r = 4;
print(i);			   # 4
```

:bangbang: [Cannot be `Nothing`][]

:bangbang: [Has no default][].

**TODO: taking a reference converts locals to mutex-protected objects (similar to closures):**
```
reference<int> r;
if (...) {
	int i;
	r \= \i;
} else {
	int j;
	r \= \i;
}}
printf("%N\n", r);
```

**TODO new operator `\=`**

**TODO should references be subtypes of `any`?**

**TODO `reference<int>` and `reference<*int>` are unrelated types**

### Callable types
Syntax example:
```
code<*int(string, hash<string, int>)>
```
is the type of a function that takes a string and a hash of strings to ints and returns an optional *int.

:bangbang: [Cannot be `Nothing`][]

:bangbang: [Has no default][].

**TODO varargs**

**TODO should functions be subtypes of `any`?**

**TODO covariance and contravariance - is `code<int(*int)>` a subtype of `code<*int(int)>`?**

## Glossary
This section explains some of the terms used in the description of types.

### Cannot be `Nothing`
Variables of these types are never evaluated to `Nothing`. They are initialized to their default values, also the `delete` and `remove` operators set their value back to the default. This is in contrast to current version of qore.
```
int x;
printf("%N\n", x);
x = 8;
delete x;
printf("%N\n", x);
```
In this design, both outputs will be `0`, whereas in current qore both will print `Nothing`.

### Has no default
Variables of these types are never evaluated to `Nothing` and there is no default value. It is a compile error to use such variable if the compiler cannot prove it has been initialized. **TODO `delete` and `remove` operators**
```
reference<int> r;
printf("%N\n", r);	# compiler error
```
```
reference<int> r;
... any code that does not use r
int i;
r \= \i;
printf("%N\n", r);	# OK
```
```
int i;
reference<int> r;
... any code that does not use r
if (exp-that-is-always-true-but-compiler-cannot-prove-it) {
	r \= \i;
}
printf("%N\n", r);	# compiler error
```

In this design, both outputs will be `0`, whereas in current qore both will print `Nothing`.


### Value semantics
Variables of these types are treated as values, meaning that assignment behaves as if a copy was made (the actual implementation may use e.g. copy-on-write optimization) and are passed in function calls by value.
```
sub f(int a) {
  --a;
  printf("%N\n", a);
}

int x = 5;
int y = x;
--y;
printf("%N\n", x);		# prints 5
printf("%N\n", y);		# prints 4
f(x);                   # prints 4
printf("%N\n", x);		# prints 5
```

[value semantics]: #value-semantics
[Cannot be `Nothing`]: #cannot-be-nothing
[Has no default]: #has-no-default


## Ignore this
non-terminals: `Type NullablePrefix RefType NoRefType ArgsOpt Args`

tokens: `int float bool string list hash code < > ( ) * , ...`
```
Type := NullablePrefix NoRefType | NullablePrefix RefType

NullablePrefix := λ | *

RefType := reference | reference<NullablePrefix NoRefType>

NoRefType := int | float | bool | string | list | list<Type> | hash | hash<Type, Type> | code | code<Type(ArgsOpt)>

ArgsOpt := λ | Args | ... | Args, ...

Args := Type | Type, Args
```
