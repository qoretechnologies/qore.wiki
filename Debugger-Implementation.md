# Outstanding Implementation Issues

- Documentation
  - WebSocket protocol documentation
  - Client documentation
- Server output formatting
  - Custom output for each server command
  - Better output than the default `%N` output
- Server-side frame context handling vs client-side thread and program context handling
  - When setting the frame context and the `Program` context changes with that frame, the `Program` context should probably change as well - if so, does this mean that the `Program` context should be handled server-side as well?  TBD
- Implement support for calling server-side code from the debugger client

Qore issues: 
- https://github.com/qorelanguage/qore/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20debug