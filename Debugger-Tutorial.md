# Introduction
Qore is a multithreaded scripting language designed for logic embedding in the [Program class](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) with [sandboxing controls](https://docs.qore.org/current/lang/html/group__parse__options.html).  The Qore debugger supports the n:m relationship between threads and [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) containers, and allows programmers to control and inspect data in the container by stepping through code, setting breakpoints, running code, handling exceptions, inspecting the call stack, and reading and modifying variables among other things.  Additionally, the Qore debugger solution also includes a client-server architecture, which allows the debugging of Qore programs over the network.

Because the debugging solution uses the same command-line client implementation in the [DebugCmdLine module](https://docs.qore.org/current/modules/DebugCmdLine/html/index.html), debugging commands are identical whether performing local or remote debugging.

## Local debugging

Use the `qdbg` program which provides both the debug client and server and takes the script to be debugged as an argument. All following arguments belong to that program.  The debug command-line client runs in a separate thread.

    qdbg -pno-database test/qore/debug/test-debug-script.q arg1 test2

## Remote debugging

Remote debugging is supported using the `qdbg-server` and `qdbq-remote` programs. 

* `qdbg-server` provides the debug server
* `qdbg-remote` is the command line client to the debug server

Communication is over HTTP using the _WebSocket_ protocol. The _WebSocket_ protocol supports multiple clients connected to the same server, so multiple debug clients can be connected to the same debug server at any one time.

The server requires the listener socket address (ip:port) and path to the script to be run and debugged as arguments.

The client connects to the URL _ip:port/path_.
 
    qdbg-server -l 127.0.0.1:40000 test/qore/debug/test-debug-script.q arg1 test2
    qdbg-remote 127.0.0.1:40000

## Debugger shell

The simple shell supports auto complete via TAB key (just for suffix), history, help etc.

Abbreviations can be used for any command as long as the abbreviation is unique.

Type `help` to get a list of valid commands, `session` to get information about the current debugging session.

### Quick Start

Start the local debugging session (`qdbg`) or connect to the remote server (`qdbg-remote`); the following table contains a subset of common commands:

|Command|Description|
|-|-|
|`pgm list`|list [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) containers|
|`pgm` *id*|set [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) context|
|`pgm add`|set current [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) as a debug target|
|`pgm stop`|tells the debug server to transfer control to the debug client when the current [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html) executes|
|`bt`|show thread backtrace for a stopped [Program](https://docs.qore.org/current/lang/html/class_qore_1_1_program.html)|
|`frame` *id*|set new frame location in the backtrace|
|`thread local`|show local variables in frame|
|`thread local` *var*|show value of given local variable|
|`thread local` *var* *value*|set new value for local variable|
|`go`|release control back to program|
|`help`|show help text| 

### Program context 

To get list of available programs use `pgm list` command. The result shows pgmId, script file name, number of threads and info if program may be debugged and if it is debugged. Note that programs are by default allowed to be debugged, if it is security concern use `%no-debugging` directive.

    qdbg> pgm list
      1 : qdbg                   thr:  2 dbg: 0/0
      2 : DebugCmdLine.qm        thr:  1 dbg: 0/0
      3 : DebugUtil.qm           thr:  0 dbg: 0/0
      4 : Util.qm                thr:  0 dbg: 1/0
      5 : DebugProgramControl.qm thr:  2 dbg: 0/0
      6*: test-debug-script.q    thr:  1 dbg: 1/0

For future work with particular program we need know pgmId to setup context.

    qdbg> pgm set 6
    remote program context set to "6"

To display current context program info use

    qdbg> pgm
      6 :
        scriptName : "test-debug-script.q"
        scriptPath : "test/qore/debug/test-debug-script.q"
        threads : [2]
        debugging : True
        debugged : True
        interrupted : [2]
or 

    qdbg> pgm get
      6

We can inspect parsing directives:

    qdbg> pgm options
      PO_ALLOW_BARE_REFS
      PO_ASSUME_LOCAL
      PO_NEW_STYLE

See _PO_NO_DEBUGGING_ directive for _gdbg_ program. It means debugger cannot get internals for it.

    qdbg> pgm set 1
    remote program context set to "1"
    qdbg> pgm options
      PO_NO_TOP_LEVEL_STATEMENTS
      PO_ALLOW_BARE_REFS
      PO_ASSUME_LOCAL
      PO_NEW_STYLE
      PO_NO_DEBUGGING
      PO_ALLOW_DEBUGGER

We can also get _%define_ values 

    qdbg> pgm defines
      HAVE_ATOMIC_OPERATIONS : True
      HAVE_CLOSE_ALL_FD : True
      HAVE_DETERMINISTIC_GC : True
      HAVE_FILE_LOCKING : True
      HAVE_FORK : True
      HAVE_GETPPID : True
      HAVE_IS_EXECUTABLE : True
      ...

Program context also provides info about global variables

    qdbg> pgm global ARGV
    list ARGV = [{type: "string", value: "arg1"}, {type: "string", value: "test2"}]

The global variable can be modified. 

    qdbg> pgm global globalString
    nothing globalString = null
    qdbg> pgm global globalString NEW
      ok
    qdbg> pgm global globalString
    string globalString = "NEW"

[parse_to_qore_value](https://qoretechnologies.com/manual/qorus/latest/qore/modules/Util/html/namespace_util.html#a89e8791492287386ece443123163cc7c) is used to pass non trivial values.

    qdbg> pgm global globalAny "(a=(b=(c=x, 2, 3)))"
      ok
    qdbg> pgm global globalAny                      
    hash globalAny = {a: {b: [{c: "x"}, 2, 3]}}

Currently is impossible to get/set particular values from hash or list. 

### Go and stop

The _run_ command get program running again till next event is triggered, see _Run state_.

    qdbg> go step
    2017-12-05 22:11:54.553140: run/step, pgm: 6, tid: 2
    2017-12-05 22:11:54.553834: interrupt/step, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:47, stmtid: 9)
    qdbg> go step 
    2017-12-05 22:11:56.469166: run/step, pgm: 6, tid: 2
    2017-12-05 22:11:56.472726: interrupt/funcEnter, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:19, stmtid: 1)
    qdbg> go untilreturn
    2017-12-05 22:12:18.914171: run/untilreturn, pgm: 6, tid: 2: cmd "run": action null: run "untilreturn"
    2017-12-05 22:12:18.914850: interrupt/funcExit, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:19, stmtid: 1)

When the program is running then can be interrupted manually.  

    qdbg> program stop 
    ok
    qdbg> program stop 2
    ok


### Thread context

User must set thread which is to be controlled.

    qdbg> thread set 2
    remote thread context set to TID 2

To get current context

    qdbg> thread
    TID context: 2

In the thread context the stack can be inspected

    qdbg> stack
    TID 2 call stack:
     - 0: TestClass::log() (test/qore/debug/test-debug-script.q:46-46 user)
     - 1: main() (test/qore/debug/test-debug-script.q:60-60 user)
     - 2: Program::run() (bin/qdbg:126-126 builtin)
     - 3: DebugWrapper::background operator() (bin/qdbg:126-126 new-thread)

The debugger can set particular frame and get or set local variable value

    qdbg> frame
    1
    qdbg> thread local fmt
    string fmt = "TestClass::log() %s
    "
    qdbg> frame 1
    frameId set to "1"
    qdbg> thread local i        
    integer i = 0
    qdbg> thread local i 99
    i: value set to: 99
    qdbg> thread local i
    integer i = 99

There are special debug variables. The _event_ print-out current event info.

    qdbg> thread debug event
      type : event
      cmd : interrupt
      pgmid : 6
      tid : 2
      stamp : 2017-12-05 21:50:33.377561 Tue +01:00 (CET)
      func : funcEnter
      runstate : step
      frame : 0
      statementid : 29
      file : "test/qore/debug/test-debug-script.q"
      line : 14

The _flow_ variable can change flow for loops and function in block/step event. It is get/set variable. See _Flow control_ paragraph.

    qdbg> thread debug flow
      none
    qdbg> thread debug flow break
    qdbg> thread debug flow
      break
    qdbg> go run

The _dismiss_ variable is available in exception event. When true then flow will go on as the event would have not happened.

    2017-12-05 22:27:17.300077: interrupt/exception, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:53, stmtid: 16)
    qdbg> go step
    2017-12-05 22:28:19.637586: run/step, pgm: 6, tid: 2
    2017-12-05 22:28:19.640177: run/step, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:55, stmtid: 17)
    qdbg> thread local ex
    hash ex = {type: {type: "string", value: "System"}, file: {type: "string", value: "test/qore/debug/test-debug-script.q"}, line: {type: "integer", value: 53}, endline: {type: "integer", value: 53}, source: {type: "string", value: ""}, offset: {type: "integer", value: 0}, callstack: {type: "list", value: []}, err: {type: "string", value: "DIVISION-BY-ZERO"}, desc: {type: "string", value: "division by zero found in integer expression"}

And with setting _dismiss_ to true skips exception block. There is limitation that at this time is exception info not available.

    2017-12-05 22:31:14.733864: interrupt/exception, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:53, stmtid: 16)
    qdbg> thread debug dismiss true
    qdbg> thread debug dismiss     
      true
    qdbg> go step
    2017-12-05 22:31:40.521728: run/step, pgm: 6, tid: 2
    2017-12-05 22:31:40.522376: interrupt/step, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:57, stmtid: 19)


The _result_ provides get/set access for value to be returned from user function. It is available in _funcEvent_ only.

    2017-12-05 22:24:18.921484: interrupt/funcExit, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:28, stmtid: 20)
    qdbg> thread debug result
    string result = "F-0"
    qdbg> thread debug result F-1
      ok
    qdbg> thread debug result
    string result = "F-1"

### Breakpoints

More advanced technique is setting breakpoints, run program and wait till program flow reaches breakpoint, program is interrupted and an event is triggered. Breakpoint itself consists from list of statements. The statement is location in Qore source code, i.e. reference is file name and line number. File name can be omitted when there is only one file. Breakpoint also has properties to control his behaviour.

*  **id**: unique generated identifier
*  **enable**: enable or disable breakpoint
*  **policy**: when a program is multi-threaded then policy works with thread list to select which threads the breakpoint belongs to. 
* * _none_: does not provide any thread selection, i.e. breakpoint is assigned to all threads, 
* * _accept_: the threads enumerated in list are assigned to breakpoint 
* * _reject_: the threads not enumerated in list are assigned to breakpoint
*  **thread**: list of threads

To create breakpoint for line 35 and run program:
 
    qdbg> break create
      1
    qdbg> break list
        id : 1
        enabled : true
        policy : none
    qdbg> statement assign 1 35
    ok
    qdbg> break list
        id : 1
        enabled : true
        policy : none
        statements :
            id : 28
            file : "test/qore/debug/test-debug-script.q"
            source : ""
            offset : 0
            start_line : 35
            end_line : 35
    qdbg> go run
    2017-12-05 22:58:11.538881: run/run, pgm: 6, tid: 2

    2017-12-05 22:58:11.542634: interrupt/step, pgm: 6, tid: 2, (test/qore/debug/test-debug-script.q:35, stmtid: 28)

To activate breakpoint only for thread 2

    qdbg> break policy 1 accept
    ok
    qdbg> break thread 1 2
    ok
    qdbg> break list
        id : 1
        enabled : true
        threads : [2]
        policy : accept
        statements :
            id : 28
            file : "test/qore/debug/test-debug-script.q"
            source : ""
            offset : 0
            start_line : 35
            end_line : 35

To disable breakpoint

    qdbg> break disable 1
    ok
    qdbg> break list
        id : 1
        enabled : false
        threads : [2]
        policy : accept
        statements :
            id : 28
            file : "test/qore/debug/test-debug-script.q"
            source : ""
            offset : 0
            start_line : 35
            end_line : 35

To remove statement from breakpoint

    qdbg> statement unassign 1 35
    ok
    qdbg> break list
        id : 1
        enabled : false
        threads : [2]
        policy : accept

### Extras

Help command support also code completion and provided more info. It also displays command aliases.

    qdbg> help
    Command root list: break, bt (backtrace, stack), cmd, frame, go, help, history, pgm (program), quit, session, stmt (statement), thread, version
    qdbg> help break
    break: breakpoint related commands

    Subcommand list: create, delete, disable, enable, list, policy, statement, thread

To test connection with server use **version** command. When connection is broken then there is no _host_.

    qdbg> version
      client :
        class : DebugCommandLineRemote
      host :
        class : WebSocketDebugProgramControlHost

**session** command provides overview about current session and also enable save to external file and restore it later. Note that matching is using pgmId, breakpointId, filename, line number etc. So when it changes then session may not be retrieved to the same state.

    qdbg> session 
    + "test-debug-script.q" (program 6, 1 blocked 1 thread, 1 breakpoint (enabled: 0))
      - blocked 1 TID: 2

_cmd_ command sends raw command to server. The command has form of path with included parameters.

    qdbg> cmd version
    Result: {class: "DebugProgramControlLocal"}
    qdbg> cmd program//list
    Result: {1: {scriptName: "qdbg", scriptPath: "bin/qdbg", threads: [1, 2], debugging: False}, 2: {scriptName: "DebugCmdLine.qm", scriptPath: "/home/tma/work/qore/qore/qlib/DebugCmdLine.qm", threads: [1], debugging: False}, 3: {scriptName: "DebugUtil.qm", scriptPath: "/home/tma/work/qore/qore/qlib/DebugUtil.qm", threads: [], debugging: False}, 4: {scriptName: "Util.qm", scriptPath: "/usr/local/share/qore-modules/0.8.13/Util.qm", threads: [], debugging: True}, 5: {scriptName: "DebugProgramControl.qm", scriptPath: "/home/tma/work/qore/qore/qlib/DebugProgramControl.qm", threads: [1, 2], debugging: False}, 7: {scriptName: "test-debug-script.q", scriptPath: "test/qore/debug/test-debug-script.q", threads: [2], debugging: True, debugged: True, interrupted: [2]}}

Thread related commands require a parameters not passed via command path.
 
    qdbg> cmd thread/stack     
    Result: {err: "DEBUG-HANDLER-ERROR", desc: "cannot process command \"thread/stack\""}
    qdbg> cmd thread/stack "(tid=2)"
    Result: [{function: "interrupt: attach", line: 128, endline: 128, file: "bin/qdbg", source: null, offset: 0, typecode: 0, type: "user", current: True}, {function: "Program::run", line: 128, endline: 128, file: "bin/qdbg", source: null, offset: 0, typecode: 1, type: "builtin"}, {function: "DebugWrapper::background operator", line: 128, endline: 128, file: "bin/qdbg", source: null, offset: 0, typecode: 2, type: "new-thread"}]

Similar situation is when setting variable value

    qdbg> pgm
      7 :
        scriptName : "test-debug-script.q"
        scriptPath : "test/qore/debug/test-debug-script.q"
        threads : [2]
        debugging : True
        debugged : True
        interrupted : [2]
    qdbg> cmd program/7/global/globalAny/set "(value=1)"
    Result: "ok"
    qdbg> cmd program/7/global/globalAny/get            
    Result: {type: "integer", value: 1}
    qdbg> pgm global globalAny
    integer globalAny = 1

# Internal Implementation

The server intercept engine at Qore statement level and passes events to the debug client. The condition is that the a _Program_ instance is added to list of programs being debugged. When is added then the client is notified before next Qore statement is executed in any thread. The program is interrupted, client is notified with _attach_ event and the server is waiting for response is called _runstate_ and controls how the server will continue.

## Events

* **onAttach**: executed once for every thread on the first Qore statement after the program is registered for debugging
* **onBlock**: executed when Qore block is entered. For each bloack statement is executed **onStep** event
* **onStep**: executed before a statement is executed
* **onFunctionEnter**: executed when entered to a user function
* **onFunctionExit**: executed when entered to a user function. If the function returns value then the client may inspect/change **result** value
* **onException**: executed when an exception is raised. **ExceptionInfo** is available and the client may **dismiss** exception, i.e. the program will continue as the exception would not been raised.
* **onDetach**: executed when server is detached from program

## Runstate

* **detach**: debugger detaches from program, i.e. the program is left running and is no more debugged
* **run**: the program is left running, but it can be interrupted manually, on breakpoint or when an exception is raised
* **step**: execute next Qore statement and break again
* **stepover**: execute next Qore statement and break again but skip any procedure calls
* **untilreturn**: execute till program flow will leave Qore procedure

## Flow control

When debugging in a loop then might help control flow from debugger, e.g. to exit never-ending loop

* **none**: program will continue next regular statement
* **return**: program will exit current procedure
* **break**: program will break current loop
* **continue**: program will continue next iteration
