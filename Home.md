Welcome to the FiVES wiki!

## Plugin System

FiVES core is a very slim and simple application. The main functionality is provided by plugins. Plugins both introduce new components and attributes that can be accessed on entities, and implement a piece of logic to enhance the capabilities of the FiVES system.
Plugins are loaded during the startup routine of the server. Once the server is running, all resources provided by the plugins, i.e. component and attribute definitions as well as newly introduced KIARA services, are immediately available.

### Loading Plugins

During the startup, FiVES automatically loads all plugins that are contained in the FiVES' plugin folder. This folder can be specified in the configuration file (Fives.exe.config). Plugins are not loaded in any specific order. If there are any dependencies between plugins that demand for one plugin to be loaded before another, this dependency must be specified in the code of the plugins (see next section on how to write plugins). If loading a plugin fails for any reason, its capabilities are not available for the running server. A failing plugin, however, will not influence any of the other plugins, unless they depend on the failed plugin.

### Writing Plugins

A plugin is written as a C# library that implements FiVES _IPluginInitializer_ Interface:
<pre>
    public interface IPluginInitializer
    {
        string GetName();
        List<string> GetDependencies();
        void Initialize();
    }
</pre>

With the following methods:
* GetName: Returns the name of the Plugin
* GetDependencies: A list of the names of all plugins the new plugin depends on
* Initialize: This function is called by PluginLoader when the plugin is loaded

Note that there is no protection or detection of circular dependencies of the plugins. It is up to the
developers to ensure that there no such dependencies. If such a dependecy loop is present, none of these plugins will be initialized. Similarly, if a plugin depends on another plugin that is never initialized or loaded, the first plugin will never be initialized either

### Defining new Components

Plugins introduce new Components by first defining the components' layouts and then register these layouts to the registry. A component layout defines the set of attributes that form the component by specifying the attributes' types and names. Attributes can be of any standard type that supports implicit cast.
New attributes are defined on a layout using _addAttribute_


`public void AddAttribute<T>(string name);`

`public void AddAttribute<T>(string name, object defaultValue);`


Specifying no default value will use the attribute's type's default value instead.
 As soon as the plugin was loaded, the new component and its attributes can be accessed via the square bracket operator.
## Network synchronization

### KIARA Services

FiVES exposes a set of functions to KIARA. Clients use these functions to send data to the server and register to receive updates from the server. The functions that contribute to the KIARA-Service-Interface are usually introduced by plugins that also introduce the components and attributes which are effected by the respective service function. For a list of services and functions that are currently implemented in FiVES, please have a look at the documentation of the [[KIARA-Service-Interface]].