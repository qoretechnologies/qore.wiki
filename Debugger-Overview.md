# Introduction
Qore language is a script language parsed when script is loaded into _Program_ container. Debugging means ability to control and inspect running Qore script in _Program_, i.e. stepping through code, set breakpoint, run code, trigger when an exception is raised, inspect call stack, read and modify variables. Qore host may run more independent _Program_ instances, each instance may run in one or more threads, threads may be shared between programs. To enable blocking and non-blocking control of script the Qore host must implement a debug server in separate thread. The other client front end connects to debug server. 

The server intercept interpretter stuff at Qore statement level and passes events to the debeg client. The condition is that the a _Program_ instance is added to list of programs being debugged. When is added then the client is notified before next Qore statement is executed in any thread. The program is interrupted, client is notified with _attach_ event and the server is waiting for response is called _runstate_ and controls how the server will continue.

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

# Flow control

When debuuging in a loop then might help control flow from debugger, e.g. to exit never-ending loop

* **none**: program will continue next regular statement
* **return**: program will exit current procedure
* **break**: program will break current loop
* **continue**: program will continue next iteration

There are two scenarios

1  local debugging when client and server are running the same machine
2  remote debugging when client and server are not running the same machine and communicating over network.

## Local debugging

It is satisfied using `qdbg` utility implementing both server and client which takes script being debugged as argument. All following arguments belong to that program. Client is running in separate thread.

## Remote debugging

It is supported using `qdbg-server` and `qdbq-remote` utility pair. The former implements debug server where is program being debugged is executed, the latter is command line client. Communication is over _HTTP via Websocket_. The _Websocket_ protocol supports more websocket client to be connected to one server so more clients may control one program. The server specifies listen socket (ip:port) and path. The client connects to the URL _ip:port/path_. 
## Debug server

The server intercept interpretter stuff at Qore statement level and passes 
## Debug client

It is command line application. 

Command examples:
Code completition is implemented for the command line suffix only. To get info use _help cmd ..._.

To get list of available programs use _pgm list_ command. The result shows pgmId, script file name, number of threads and info if program may be debugged and if it is debugged.

    qdbg> pgm list
      1: qdbg                   thr:  2 dbg: 0/0
      2: DebugCmdLine.qm        thr:  1 dbg: 0/0
      3: DebugUtil.qm           thr:  0 dbg: 0/0
      4: Util.qm                thr:  0 dbg: 1/0
      5: DebugProgramControl.qm thr:  2 dbg: 0/0
      6: test-debug-script.q    thr:  1 dbg: 1/1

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

