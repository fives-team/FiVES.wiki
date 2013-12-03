This is a collection of interfaces for various plugins

### Terminal plugin

Provides an interface for other plugins to add new commands, e.g.

```c#
public void StopApp(string commandLine) {
  // ...
}

Terminal.Instance.RegisterCommand("quit", "Terminates the application", false, StopApp);
```

Here is the signature for the `Terminal.RegisterCommand` method:

```c#
public void RegisterCommand(string name, string helpText, bool caseSensitive, 
                            Action<string> handler, List<string> aliases = null);
```

Here:
* `name` - name of the command
* `helpText` - text printed in the help command
* `caseSensitive` - whether name of the command is case sensitive (if false, these work too: "Quit", "qUIt")
* `handler` - method to be called, full command line is passed as one argument (e.g. "quit arg1 arg2")
* `aliases` - an optional list of aliases (e.g. "q", "exit")