Welcome to the FiVES wiki! In the following, you will find an overview of main concepts of FiVES. For a more detailed description on the different aspects, please have a look at the respective documentation pages:

**Architecture and implementation details:**

* [[FiVES Architecture]]
* [[Web Client]]

**Development Guidelines:**
* [[Manual Tests]]

## World Representation

FiVES stores the world internally represented in a ECA (_Entity-Component-Attribute_) model. In this model, every object in the world is represented as an _Entity_. Entities don't carry any data on their own. They can be considered as 'empty objects'. Instead, information is attached to entities by specifying _Components_, which in turn contain a set of typed _Attributes_ . That means, that the information that describes an entity is entirely contained in its components.

FiVES does not make any assumptions about what components are needed to describe an Entity in a meaningful way, i.e. there are no components that are added to entities by default. It's completely up to the user to decide for which components to use by picking the respective set of FiVES plugins (see next section).

### Accessing Components

As soon as a component was added to an entity, it can be accessed via the square bracket operator (_[]_) and the component's name. Attributes of the component can be accessed analogously on the component:

<pre>
entity["position"]["x"] = 4.0f; // sets x coordinate of entities position
float x = (float)entity["position"]["x"]; // we need a cast here as attributes store their values as object internally
Console.WriteLine(x); // Output: '4.0'
</pre>


 When trying to access a component or one of its attributes that is known to FiVES (thus was previously introduced by a plugin), but not yet instantiated, it gets instantiated upon first access (_lazy initialization_). For the case of attributes, their value is set to the default value specified by the plugin upon initialization.
When trying to access a component or attribute that was not introduced by a plugin before, either by trying to access components of a plugin that was not loaded, or by providing a wrong name of component or attribute, the user will encounter an exception.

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