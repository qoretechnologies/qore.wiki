**HowTo: Embed and Sandbox User-Defined Code**

*Allow your application or script to be extended / instrumented by safely embedding, sandboxing, and executing user-defined code*

# Create the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) Logic Container

Embedding Qore is performed with the [Program class](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) which serves as the logic container for Qore code; sandboxing restrictions and control over the API present in the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object are specified with a binary or'ed combination of [parse options](https://docs.qore.org/current/lang/html/group__parse__options.html).

## Sandboxing Restrictions

For example, to allow code to be embedded with the basic Qore language API but with only the possibility to execute logic (I/O, threading, external access, etc prohibited), then you can create your [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object with the [PO_LOCKDOWN](https://docs.qore.org/current/lang/html/group__parse__options.html#ga32ca9503dd181920af97c058d9bd1164) parse restriction as in the following example:

```Perl
Program p(PO_LOCKDOWN);
```

Some other example sandboxing restriction/permission constants are listed in the following table:

Sandbox Option|Description
---|---
[PO_ALLOW_INJECTION](https://docs.qore.org/current/lang/html/group__parse__options.html#ga1c78ca9bda4b8f5b2ad669c48fe0368d)|Allows code/dependency injections in the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container
[PO_NO_DATABASE](https://docs.qore.org/current/lang/html/group__parse__options.html#gac496a9d9bcf9d5c626c8c267c73a83bc)|Prohibits access to DB functionality in the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container
[PO_NO_EXTERNAL_INFO](https://docs.qore.org/current/lang/html/group__parse__options.html#ga213aab826b55076c29ffeecebbaea237)|Prohibits access to information about the external computing environment (see [%no-external-info](https://docs.qore.org/current/lang/html/parse_directives.html#no-external-info) for more info)
[PO_NO_EXTERNAL_PROCESS](https://docs.qore.org/current/lang/html/group__parse__options.html#gaab2d8faa88f066837e100152187e6368)|Prohibits access to external process functionality (ex: [system()](https://docs.qore.org/current/lang/html/group__library__functions.html#gab480d27a192337309e6497158df8e54c), [exec()](https://docs.qore.org/current/lang/html/group__library__functions.html#ga62b13320abd1919d456e2cb84390b0b2), [backquote()](https://docs.qore.org/current/lang/html/group__misc__functions.html#gaf1f9e78591e0726d73eaf1639efa2611), etc)
[PO_NO_FILESYSTEM](https://docs.qore.org/current/lang/html/group__parse__options.html#ga5e466ed886222f0b57b0a399b455be71)|Disallows access to the filesystem
[PO_NO_MODULES](https://docs.qore.org/current/lang/html/group__parse__options.html#gaccf9af08f7acb25e66b777dcb4c4563b)|Disallows accessing or loading modules
[PO_NO_NETWORK](https://docs.qore.org/current/lang/html/group__parse__options.html#ga20400e83c6271a294a48b15a8f952efa)|Prohibits accessing the network
[PO_NO_PROCESS_CONTROL](https://docs.qore.org/current/lang/html/group__parse__options.html#ga10d8e3f76c427b0f974529de572dd0ec)|Prohibits access to functionality that affects the process as a whole ([abort()](https://docs.qore.org/current/lang/html/group__library__functions.html#ga4a51c4086a24e58fdeafe467d8188fbf), [exit()](https://docs.qore.org/current/lang/html/group__library__functions.html#ga3ec32747f455642fd9ce503094a5cc85), [exec()](https://docs.qore.org/current/lang/html/group__library__functions.html#ga62b13320abd1919d456e2cb84390b0b2), [fork()](https://docs.qore.org/current/lang/html/group__library__functions.html#ga38309c0ab1c849afc031dd8547b1ac65), and [many more](https://docs.qore.org/current/lang/html/parse_directives.html#no-process-control))
[PO_NO_TERMINAL_IO](https://docs.qore.org/current/lang/html/group__parse__options.html#gaa92bf6eafb76a4ccf1a0d0df45b13363)|Disallows input or output to the terminal
[PO_NO_THREAD_CONTROL](https://docs.qore.org/current/lang/html/group__parse__options.html#ga16d8c2b85171b6673b60b5f7d0eaf5eb)|Prohibits access to functionality related to starting or terminating threads, as well as thread-local data and managing [thread resources](https://docs.qore.org/current/lang/html/threading.html#thread_resources)

For the full list, see [Parse Option Constants](https://docs.qore.org/current/lang/html/group__parse__options.html)

> **Note**:
> - See [Parse Options](https://docs.qore.org/current/lang/html/group__parse__options.html) for a full list of sandboxing restrictions
> - if [PO_NO_CHILD_PO_RESTRICTIONS](https://docs.qore.org/current/lang/html/group__parse__options.html#gaa567ec1170360b9ca111402c5179109f) is set in a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container, then embedded code in that [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container can escape the sandbox; this option is not set by default and must be set explicitly because it allows child [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects to have fewer restrictions than the parent.  By default (without this option), child [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects are restricted to the [Parse Options](https://docs.qore.org/current/lang/html/group__parse__options.html) set in the parent.

## Define the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html)'s API

To restrict the user and system API symbols available to the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container, use the [PO_NO_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga922d0591649ab5fcfa6d6ca3df24a48a), [PO_NO_SYSTEM_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga0b4be620288f71a4b591608c931082d0), or the [PO_NO_USER_API](https://docs.qore.org/current/lang/html/group__parse__options.html#ga58354296ab988435714ebba1fffd59ae) parse options.  These parse options control the API that's imported into the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container; by default all system symbols are imported and all user symbols declared `public` are imported; using the preceding parse options can override this behavior.

> **Note**: System symbols that are imported into a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container may not be accessible due to other parse restrictions; for example, if [PO_NO_FILESYSTEM](https://docs.qore.org/current/lang/html/group__parse__options.html#ga5e466ed886222f0b57b0a399b455be71) is set, then the [ReadOnlyFile](https://docs.qore.org/current/lang/html/class_qore_1_1_read_only_file.html) class cannot be used, even though the symbol is imported in the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) container.

A custom API can be provided to the embedded code by calling [Program::importClass()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a9bdcf3694aceba4d1add5b38a960c603), [Program::importFunction()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a9a2e3da4029c50643169cbb72e57f494), and [Program::importGlobalVariable()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a5db34046e2722a8519642ad98f412ed3) (among others) as in the following example:
```Perl
Program pgm(PO_NEW_STYLE|PO_STRICT_ARGS|PO_REQUIRE_TYPES|PO_NO_FILESYSTEM);
pgm.importClass("SecureFile");
pgm.importFunction("secure_hstat");
```

# Import the User Code

Once the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object has been created, code can then be imported into the object with the [Program::parse()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a0715fb41ec36cd5648d6ec2baeb79f43) method.

Alternatively, to parse code from multiple sources into a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object and maintain the source locations for that code, use the [Program::parsePending()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a9afe5b8571dae845c49cd1f5f40c3722) and [Program::parseCommit()](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#a789d84e0f40137ad3b38064378b50e1b) methods.

> **Note**: All of the preceding methods have variants to accept a [warning mask](https://docs.qore.org/current/lang/html/group__warning__constants.html), which allows for a [hash of warning information](https://docs.qore.org/current/lang/html/exception_handling.html#exception_hash) to be returned for potential warning logging and reporting.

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

# Call the Embedded User Code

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

> **Note**: [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects can be created and destroyed at runtime.  Be aware that any objects created from a [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) object that is destroyed will become invalid when the [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) is destroyed.  Object factories can be implemented in [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) objects that persist at least as long as the lifetime of the objects created from them, or alternatively from [user modules](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules).  [User modules](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules) always persist for the entire lifetime of the process; it's not possible to unload or reload a [user module](https://docs.qore.org/current/lang/html/qore_modules.html#user_modules) once loaded (except in the special case of [code injections](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html#ac8d3d043264896d3ca4fdef405936776) which is meant for dependency injections and requires the [PO_ALLOW_INJECTION](https://docs.qore.org/current/lang/html/group__parse__options.html#ga1c78ca9bda4b8f5b2ad669c48fe0368d) parse option).
