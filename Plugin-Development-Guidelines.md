A plugin is written as a C# library that implements FiVES _IPluginInitializer_ Interface:

```c#
public interface IPluginInitializer
{
    /// The name of the plugin.
    string Name { get; }

    /// List of names of the plugins on whose functionality (classes) this plugin depends on.
    List<string> PluginDependencies { get; }

    /// List of names of the components that this plugin accesses.
    List<string> ComponentDependencies { get; }

    /// Initializes the plugin. This method will be called by the plugin manager when all dependency plugins have
    /// been satisfied.
    void Initialize();
}
```

Note that there is no protection or detection of circular dependencies of the plugins. It is up to the
developers to ensure that there are no such dependencies. If such a dependency loop is present, none of these plugins will be initialized. Similarly, if a plugin depends on another plugin that is never initialized or loaded, the first plugin will never be initialized either

### Creating new plugin

1. Create a new project of type Class Library in the folder `<root>/Plugins/<plugin-name>`.
2. Make sure target .NET framework is 4.0
2. Set its output directory to `<root>/Binaries/<configuration>`:
    1. In Visual Studio
        1. Open project properties
        1. Select Build on the left
        1. Set Configuration to `Debug`
        1. Set `Output path` to `..\..\Binaries\Debug\`
        1. Set Configuration to `Release`
        1. Set `Output path` to `..\..\Binaries\Release\`
        1. Save changes (Ctrl + S)
    2. In MonoDevelop
        1. Open project properties
        1. Select Build -> Output on the left
        1. Set Configuration to `All Configurations`
        1. Set `Output path` to `..\..\Binaries\$(Configuration}`
        1. Click OK
3. Set the default namespace for the plugin to `<plugin-name>Plugin`, e.g. `ConsolePlugin`.
4. Add references to the PluginManager, and optionally DomainModel, Collections and Math projects.
5. Create a class implementing `IPluginInitializer` (documented above):
    1. Property `Name` should return a **unique plugin name**.
    2. Property `PluginDependencies` should return a list of other plugin names whose functionality (classes) new plugin uses.
    3. Property `ComponentDependencies` should return a list of components on new plugin accesses.
    4. Method `Initialize` which will be called when all dependencies are satisfied. Note that plugin may also be initialized after the server is started, e.g. when a component dependency is satisfied by a plugin on a different server or a plugin dependency is satisfied using `PluginManager.LoadPlugin` method.

### General guidelines

1. Register new component definitions in the `Initialize` method.
2. Initialize static members of public classes in the `Initialize` method (`SomeClass.Instance = new SomeClass()`), rather than inline initialization (~~`public static SomeClass Instance = new SomeClass();`~~). Then any errors in the constructor will be correctly reported as part of the plugin initialization, rather than some other plugin that will use this property.
3. For optional dependencies, please use `PluginManager.AddPluginLoadedHandler`.
4. Test that your plugin does not conflict with other existing plugins.
5. Test that your plugin works in a distributed scenario (with Scalability plugin).
6. Consider that public classes in your plugin may be accessed from different threads. Implement locks where necessary.
7. Write unit-tests to test functionality provided by your plugin.
8. Document public classes and methods in your plugin.
