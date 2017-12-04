# Introduction
Qore language is a script language parsed when script is loaded into _Program_ container. Debugging means ability to control and inspect running Qore script in _Program_, i.e. stepping through code, set breakpoint, run code, trigger when an exception is raised, inspect call stack, read and modify variables. Qore host may run more independent _Program_ instances, each instance may run in one or more threads, threads may be shared between programs. To enable blocking and non-blocking control of script the Qore host must implement a debug server in separate thread. The other client front end connects to debug server. 

There are two scenarios

1  local debugging when client and server are running the same machine
2  remote debugging when client and server are not running the same machine and communicating over network.

## Local debugging
qdbg

## Remote debugging
qdbg-server
qdbq-remote



