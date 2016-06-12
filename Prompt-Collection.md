"Prompt Collection" or Deterministic Garbage Collection describes the ability of Qore to support [RAII or "initialism"](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) even in objects that participate in [cyclic directed graphs](https://en.wikipedia.org/wiki/Cycle_graph#Directed_cycle_graph).  

[RAII](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) is implemented in Qore through [class destructors](https://docs.qore.org/current/lang/html/qore_classes.html#class_special_methods) (basically C++-style class destructors).

A "cyclic directed graph" in Qore terms means that objects can be reached from themselves by traversing their [members](https://docs.qore.org/current/lang/html/qore_classes.html#class_members).

Qore generally uses strong reference counts to determine when [heap-allocated](https://en.wikipedia.org/wiki/Memory_management#HEAP) data values are current (or "in scope"); when such a data value's reference count reaches `0`, then it goes out of scope.  When an [object](https://docs.qore.org/current/lang/html/container_data_types.html#object) goes [out of scope](https://docs.qore.org/current/lang/html/container_data_types.html#object_scope), it is collected by undergoing [destruction](https://docs.qore.org/current/lang/html/qore_classes.html#class_special_methods).  Destruction simply means running the object's class `destructor()` method and dereferencing object members.

However, in case of a cycle (an object that references itself, either directly or through other objects), the reference count will never reach `0`, and, without an algorithm to deal with cycles, such objects would never be collected or destroyed.

Consider the following code:
```python
%new-style
%strict-args
%require-types

class Cycle {
    public {
        Cycle c;
    }

    constructor() {
        c = self;
    }

    destructor() {
        print("goodbye, cruel world!\n");
    }
}

Cycle cyc();
```

The class creates a cycle in the constructor by assigning `c = self`.  Immediately after this assignment and during construction, object `cyc`'s reference count will be `2`.

When the local variable `cyc` goes out of scope, the object's reference count will be `1`. 

To support prompt collection, Qore calculates the cyclic reference count of the object at the latest when `cyc` goes out of scope, which is calculated as `1`.  

The cyclic reference count defines the "high water mark" for destruction; in the case of a cycle of one object, when the object has a reference count equal to its cyclic reference count, then the object can be collected.

In the case of cycles of more than one object, all objects in the cycle must have their reference counts equal to their cycle reference counts for the cycle to be collected as a whole.  If any one object in the cycle has a reference count greater than its cycle reference count, it means that there is a valid strong reference from outside the cycle, and therefore that all members of the cycle are still valid.