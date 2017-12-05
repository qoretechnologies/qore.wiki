# Introduction
Qore language is a script language parsed when script is loaded into _Program_ container. Debugging means ability to control and inspect running Qore script in _Program_, i.e. stepping through code, set breakpoint, run code, trigger when an exception is raised, inspect call stack, read and modify variables. Qore host may run more independent _Program_ instances, each instance may run in one or more threads, threads may be shared between programs. To enable blocking and non-blocking control of script the Qore host must implement a debug server in separate thread. The other client front end connects to debug server. 

The server intercept engine at Qore statement level and passes events to the debug client. The condition is that the a _Program_ instance is added to list of programs being debugged. When is added then the client is notified before next Qore statement is executed in any thread. The program is interrupted, client is notified with _attach_ event and the server is waiting for response is called _runstate_ and controls how the server will continue.

### Events

* **onAttach**: executed once for every thread on the first Qore statement after the program is registered for debugging
* **onBlock**: executed when Qore block is entered. For each bloack statement is executed **onStep** event
* **onStep**: executed before a statement is executed
* **onFunctionEnter**: executed when entered to a user function
* **onFunctionExit**: executed when entered to a user function. If the function returns value then the client may inspect/change **result** value
* **onException**: executed when an exception is raised. **ExceptionInfo** is available and the client may **dismiss** exception, i.e. the program will continue as the exception would not been raised.
* **onDetach**: executed when server is detached from program

### Runstate

* **detach**: debugger detaches from program, i.e. the program is left running and is no more debugged
* **run**: the program is left running, but it can be interrupted manually, on breakpoint or when an exception is raised
* **step**: execute next Qore statement and break again
* **stepover**: execute next Qore statement and break again but skip any procedure calls
* **untilreturn**: execute till program flow will leave Qore procedure

### Flow control

When debugging in a loop then might help control flow from debugger, e.g. to exit never-ending loop

* **none**: program will continue next regular statement
* **return**: program will exit current procedure
* **break**: program will break current loop
* **continue**: program will continue next iteration

### Local debugging

It is satisfied using `qdbg` utility implementing both server and client which takes script being debugged as argument. All following arguments belong to that program. Client is running in separate thread.

    qdbg -pno-database test/qore/debug/test-debug-script.q arg1 test2

### Remote debugging

It is supported using `qdbg-server` and `qdbq-remote` utility pair. The former implements debug server where is program being debugged is executed, the latter is command line client. Communication is over _HTTP via _Websocket_. The _Websocket_ protocol supports more websocket client to be connected to one server so more clients may control one program. The server specifies listen socket (ip:port) and path. The client connects to the URL _ip:port/path_.
 
    qore bin/qdbg-server -l 127.0.0.1:40000 test/qore/debug/test-debug-script.q arg1 test2
    qdbg-remote 127.0.0.1:40000

## Debugger shell

The simple shell supports auto complete via TAB key (just for suffix), history, help etc.

### Program context 

To get list of available programs use _pgm list_ command. The result shows pgmId, script file name, number of threads and info if program may be debugged and if it is debugged. Note that programs are by default allowed to be debugged, if it is security concern use _%no-debugging_ directive.

    qdbg> pgm list
      1: qdbg                   thr:  2 dbg: 0/0
      2: DebugCmdLine.qm        thr:  1 dbg: 0/0
      3: DebugUtil.qm           thr:  0 dbg: 0/0
      4: Util.qm                thr:  0 dbg: 1/0
      5: DebugProgramControl.qm thr:  2 dbg: 0/0
      6: test-debug-script.q    thr:  1 dbg: 1/0

For future work with particular program we need know pgmId to setup context.

    qdbg> pgm set 6
    remote program context set to "6"

To display current context program info use

    qdbg> pgm
    hash: (1 member)
      6 : hash: (6 members)
      scriptName : "test-debug-script.q"
      scriptPath : "test/qore/debug/test-debug-script.q"
      threads : list: (1 element)
        [0]=2
      debugging : True
      debugged : True
      interrupted : list: (1 element)
        [0]=2
or 

    qdbg> pgm get
    "6"

We can inspect parsing directives:

    qdbg> pgm options
    list: (3 elements)
    [0]="PO_ALLOW_BARE_REFS"
    [1]="PO_ASSUME_LOCAL"
    [2]="PO_NEW_STYLE"

See _PO_NO_DEBUGGING_ directive for _gdbg_ program. It means debugger cannot get internals for it.

    qdbg> pgm set 1
    remote program context set to "1"
    qdbg> pgm options
    list: (6 elements)
    [0]="PO_NO_TOP_LEVEL_STATEMENTS"
    [1]="PO_ALLOW_BARE_REFS"
    [2]="PO_ASSUME_LOCAL"
    [3]="PO_NEW_STYLE"
    [4]="PO_NO_DEBUGGING"
    [5]="PO_ALLOW_DEBUGGER"

We can also get _%define_ values 

    qdbg> pgm define
    hash: (45 members)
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
    hash: (2 members)
      type : "list"
      value : list: (2 elements)
        [0]=hash: (2 members)
          type : "string"
          value : "arg1"
        [1]=hash: (2 members)
          type : "string"
          value : "test2"

The global variable can be modified
    qdbg> pgm global globalString
    hash: (1 member)
      type : "nothing"
    qdbg> pgm global globalString NEW
    ok
    qdbg> pgm global globalString
    hash: (2 members)
      type : "string"
      value : "NEW"

### Go and stop

The _run_ command get program running again till next event is triggered, see _Run state_.

    qdbg> go step
    2017-12-05 22:11:54.553140: server event: pgm 6: tid 2: cmd "run": action null: run "step"
    2017-12-05 22:11:54.553834: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:47 stmtid 9): cmd "interrupt": action "step": run "step"
    qdbg> go step 
    2017-12-05 22:11:56.469166: server event: pgm 6: tid 2: cmd "run": action null: run "step"
    2017-12-05 22:11:56.472726: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:19 stmtid 1): cmd "interrupt": action "funcEnter": run "step"
    qdbg> go untilreturn
    2017-12-05 22:12:18.914171: server event: pgm 6: tid 2: cmd "run": action null: run "untilreturn"
    2017-12-05 22:12:18.914850: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:19 stmtid 1): cmd "interrupt": action "funcExit": run "untilreturn"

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
    fmt: type "local"
    value: {type: "string", value: "TestClass::log() %s
    "}
    qdbg> frame 1
    frameId set to "1"
    qdbg> thread local i        
    i: type "local"
    value: {type: "integer", value: 0}
    qdbg> thread local i 99
    i: value set to: 99
    qdbg> thread local i
    i: type "local"
    value: {type: "integer", value: 99}

There are special debug variables. The _event_ print-out current event info.

    qdbg> thread debug event
    hash: (11 members)
      type : "event"
      cmd : "interrupt"
      pgmid : 6
      tid : 2
      stamp : 2017-12-05 21:50:33.377561 Tue +01:00 (CET)
      func : "funcEnter"
      runstate : "step"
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

    2017-12-05 22:27:17.300077: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:53 stmtid 16): cmd "interrupt": action "exception": run "run"
    qdbg> go step
    2017-12-05 22:28:19.637586: server event: pgm 6: tid 2: cmd "run": action null: run "step"
    2017-12-05 22:28:19.640177: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:55 stmtid 17): cmd "interrupt": action "block": run "step"
    qdbg> thread local ex
    ex: type "local"
    value: {type: "hash", value: {type: {type: "string", value: "System"}, file: {type: "string", value: "test/qore/debug/test-debug-script.q"}, line: {type: "integer", value: 53}, endline: {type: "integer", value: 53}, source: {type: "string", value: ""}, offset: {type: "integer", value: 0}, callstack: {type: "list", value: []}, err: {type: "string", value: "DIVISION-BY-ZERO"}, desc: {type: "string", value: "division by zero found in integer expression"}}}

And with setting _dismiss_ to true skips exception block. There is limitation that at this time is exception info not available.

    2017-12-05 22:31:14.733864: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:53 stmtid 16): cmd "interrupt": action "exception": run "run"
    qdbg> thread debug dismiss true
    qdbg> thread debug dismiss     
    true
    qdbg> go step
    2017-12-05 22:31:40.521728: server event: pgm 6: tid 2: cmd "run": action null: run "step"
    2017-12-05 22:31:40.522376: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:57 stmtid 19): cmd "interrupt": action "step": run "step"


The _result_ provides get/set access for value to be returned from user function. It is available in _funcEvent_ only.

    2017-12-05 22:24:18.921484: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:28 stmtid 20): cmd "interrupt": action "funcExit": run "step"
    qdbg> thread debug result
    F-0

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
    list: (1 element)
    [0]=hash: (3 members)
        id : 1
        enabled : "true"
        policy : "none"
    qdbg> statement assign 1 35
    ok
    qdbg> break list
    list: (1 element)
    [0]=hash: (4 members)
        id : 1
        enabled : "true"
        policy : "none"
        statements : list: (1 element)
        [0]=hash: (6 members)
            id : 28
            file : "test/qore/debug/test-debug-script.q"
            source : ""
            offset : 0
            start_line : 35
            end_line : 35
    qdbg> go run
    2017-12-05 22:58:11.538881: server event: pgm 6: tid 2: cmd "run": action null: run "run"

    2017-12-05 22:58:11.542634: server event: pgm 6: tid 2 (test/qore/debug/test-debug-script.q:35 stmtid 28): cmd "interrupt": action "step": run "run"

To activate breakpoint only for thread 2

    qdbg> break policy 1 accept
    ok
    qdbg> break thread 1 2
    ok
    qdbg> break list
    list: (1 element)
    [0]=hash: (5 members)
        id : 1
        enabled : "true"
        threads : list: (1 element)
        [0]=2
        policy : "accept"
        statements : list: (1 element)
        [0]=hash: (6 members)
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
    list: (1 element)
    [0]=hash: (5 members)
        id : 1
        enabled : "false"
        threads : list: (1 element)
        [0]=2
        policy : "accept"
        statements : list: (1 element)
        [0]=hash: (6 members)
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
    list: (1 element)
    [0]=hash: (4 members)
        id : 1
        enabled : "false"
        threads : list: (1 element)
        [0]=2
        policy : "accept"

### Extras

Help command support also code completion and provided more info. It also displays command aliases.

    qdbg> help
    Command root list: break, bt (backtrace, stack), cmd, frame, go, help, history, pgm (program), quit, session, stmt (statement), thread, version
    qdbg> help break
    break: breakpoint related commands

    Subcommand list: create, delete, disable, enable, list, policy, statement, thread

To test connection with server use **version** command. When connection is broken then there is no _host_.

    qdbg> version
    hash: (2 members)
      client : hash: (1 member)
        class : "DebugCommandLineRemote"
      host : hash: (1 member)
        class : "WebSocketDebugProgramControlHost"

**session** command provides overview about current session and also enable save to external file and restore it later. Note that matching is using pgmId, breakpointId, filename, line number etc. So when it changes then session may not be retrieved to the same state.

    qdbg> session 
    + "test-debug-script.q" (program 6, 1 blocked 1 thread, 1 breakpoint (enabled: 0))
      - blocked 1 TID: 2
