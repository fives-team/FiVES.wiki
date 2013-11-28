A plugin is written as a C# library that implements FiVES _IPluginInitializer_ Interface:

<pre>
    public interface IPluginInitializer
    {
        /// <summary>
        /// The name of the plugin.
        /// </summary>
        string Name { get; }

        /// <summary>
        /// List of names of the plugins that this plugin depends on.
        /// </summary>
        List<string> PluginDependencies { get; }

        /// <summary>
        /// List of names of the components that this plugin depends on.
        /// </summary>
        List<string> ComponentDependencies { get; }

        /// <summary>
        /// Initializes the plugin. This method will be called by the plugin manager when all dependency plugins have
        /// been loaded.
        /// </summary>
        void Initialize();
    }
</pre>

Note that there is no protection or detection of circular dependencies of the plugins. It is up to the
developers to ensure that there are no such dependencies. If such a dependency loop is present, none of these plugins will be initialized. Similarly, if a plugin depends on another plugin that is never initialized or loaded, the first plugin will never be initialized either

### Creating new plugin

1. Create a Visual Studio project in the folder `<root>/Plugins/<plugin-name>`.
2. Set its output directory to `<root>/Binaries/<configuration>`, where `<configuration>` is `Debug` and `Release` for Debug and Release target respectively:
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
3. Add a references to the PluginManager, and optionally DomainModel, Collections and Math projects.
3. Create a class implementing `IPluginInitializer` (documented above):
    1. Property `Name` should return a **unique plugin name**
    2. Property `PluginDependencies` should return a list of other plugin names whose functionality (classes) new plugin uses
    3. Property `ComponentDependencies` should return a list of components on new plugin accesses
    4. Method `Initialize` which will be called when all dependencies are satisfied. Note that plugin may also be initialized after the server is started

### General guidelines

1. Test that your plugin does not conflict with other existing plugins.
2. Test that your plugin works in a distributed scenario (with Scalability plugin).
3. Consider that public classes in your plugin may be accessed from different threads. Implement locks where necessary.
5. For optional dependencies, please use `PluginManager.AddPluginLoadedHandler`.
4. Write unit-tests to test functionality provided by your plugin.
6. Document public classes and methods in your plugin.