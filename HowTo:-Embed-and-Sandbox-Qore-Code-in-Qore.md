**HowTo: Embed and Sandbox Qore Code in Qore**

Embedding Qore is performed with the [Program class](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html); sandboxing restrictions and control over the API present in the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object are specified with a binary or'ed combination of [parse options](https://docs.qore.org/current/lang/html/group__parse__options.html).

For example, to allow code to be embedded with the basic Qore language API but with only the possibility to execute logic (I/O, threading, external access, etc prohibited), then you can create your [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object with the [PO_LOCKDOWN](https://docs.qore.org/current/lang/html/group__parse__options.html#ga32ca9503dd181920af97c058d9bd1164) parse restriction as in the following example:

```Perl
Program p(PO_LOCKDOWN);
```

Use the [PO_NO_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga922d0591649ab5fcfa6d6ca3df24a48a), [PO_NO_SYSTEM_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga0b4be620288f71a4b591608c931082d0), or the [PO_NO_USER_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga58354296ab988435714ebba1fffd59ae) parse options to control the API that's imported into [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects.

Once the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object has been created, code can then be imported into the object with the [Program::parse()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a0715fb41ec36cd5648d6ec2baeb79f43) method.

Alternatively, to parse code from multiple sources into a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object and maintain the source locations for that code, use the [Program::parsePending()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a9afe5b8571dae845c49cd1f5f40c3722) and [Program::parseCommit()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a789d84e0f40137ad3b38064378b50e1b) methods.

Note that all of the preceding methods have variants to accept a [warning mask](https://docs.qore.org/current/lang/html/group__warning__constants.html), which allows for a [hash of warning information](https://docs.qore.org/current/lang/html/exception_handling.html#exception_hash) to be returned for potential warning logging and reporting.

For example:
```Perl
# source_list is a list of hashes with "code" and "source_label" keys
Program sub get_program(list source_list) {
    # create the Program
    Program pgm(PO_NO_THREAD_CONTROL|PO_NO_PROCESS_CONTROL);

    # a list of warning information
    list wl = ();
 
    # add warnings to the list if they exist 
    code parse = sub (string code, string source_label) {
        *hash h = pgm.parsePending(code, source_label, WARN_DEFAULT|WARN_DUPLICATE_GLOBAL_VARS);
        if (h)
            wl += h;
    };

    # parse the code into the Program
    map parse($1.code, $1.source_label), code_list;

    # print warnings on stderr if "verbose" is set
    if (wl && verbose)
        map stderr.printf("WARNING: %s: %s: %s\n", get_ex_pos($1), $1.err, $1.desc), wl;

    return pgm;
}
```

Once the code has been parsed and loaded into the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object, then you can run it with [Program::run()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#aaeaa9cf51621f9c730501ae8ec948864), or you can call functions with [Program::callFunction()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#aeb266ff435f75ead255ab05429967f33) or [Program::callFunctionArgs()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#af370f5ab80f27a2dc9e733a58c13ee4f) as in the following example:

```Perl
%new-style
%strict-args
%require-types
%enable-all-warnings

list source_list = (
    (
        "code": "string sub get_message() { return \"my message\"; }",
        "source_label": "my_code.q",
    ),
);
Program pgm = get_program(source_list);
string msg = pgm.callFunction("get_message");
```

> **Note**: [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects can be created and destroyed at runtime.  Be aware that any objects created from a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object that is destroyed will become invalid when the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) is destroyed.  Object factories can be implemented in [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects that persist at least as long as the lifetime of the objects created from them, or alternatively from [user modules](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules).  [User modules](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules) always persist for the entire lifetime of the process; it's not possible to unload or reload a [user module](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules) once loaded (except in the special case of [code injections](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#ac8d3d043264896d3ca4fdef405936776)).

