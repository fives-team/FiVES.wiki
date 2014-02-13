# Terminal

_Implements the command-line interface for managing the server at run-time._

## API

```
public class Terminal
{
    public static Terminal Instance;

    /// <summary>
    /// Prints an empty line to the screen.
    /// </summary>
    public void WriteLine();

    /// <summary>
    /// Prints a given line to the screen.
    /// </summary>
    public void WriteLine(string line);

    /// <summary>
    /// Registers a command for the terminal.
    /// </summary>
    /// <exception cref="ArgumentException">
    ///   Thrown when a command or any of its aliases are already registered.
    /// </exception>
    /// <param name="name">Name of the command.</param>
    /// <param name="helpText">Help text used for this command in the help command.</param>
    /// <param name="caseSensitive">True if name is case-sensitive.</param>
    /// <param name="aliases">An optional set of aliases.</param>
    /// <param name="handler">Handler to be invoked when command is executed.</param>
    public void RegisterCommand(string name, string helpText, bool caseSensitive, Action<string> handler,
                                List<string> aliases = null);
```

## Additional Notes

This API plug-in provides can be used to register new commands. This allows to monitor and control the state of the server at run-time. For usage example, please see Client Manager.

This plug-in should be renamed either into Console or to CommandLine, as terminal is typically a device, while console is what is associated with the command-line interface.