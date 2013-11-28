Welcome to the FiVES wiki! In the following, you will find an overview of main concepts of FiVES. For a more detailed description on the different aspects, please have a look at the respective documentation pages:

**Architecture and implementation details:**

* [[FiVES Architecture]]
* [[Web Client]]

**Development Guidelines:**
* [[Manual Tests]]
* [[Plugin Guidelines]]

## World Representation

FiVES stores the world internally represented in a ECA (_Entity-Component-Attribute_) model. In this model, every object in the world is represented as an _Entity_. Entities don't carry any data on their own. They can be considered as 'empty objects'. Instead, information is attached to entities by specifying _Components_, which in turn contain a set of typed _Attributes_ . That means, that the information that describes an entity is entirely contained in its components.

FiVES does not make any assumptions about what components are needed to describe an Entity in a meaningful way, i.e. there are no components that are added to entities by default. It's completely up to the user to decide which components to use by picking the respective set of FiVES plugins (see next section).

### Accessing Components

As soon as a component is added to an entity, it can be accessed via the square bracket operator (_[]_) and the component's name. Attributes of the component can be accessed analogously on the component:

<pre>
entity["position"]["x"] = 4.0f; // sets x coordinate (attribute "x" in component "position")
float x = (float)entity["position"]["x"]; // cast is required as attribute values are stored as objects
Console.WriteLine(x); // output '4.0'
</pre>


When trying to access a component or one of its attributes that is known to FiVES (thus was previously introduced by a plugin), but not yet instantiated, it gets instantiated upon first access (_lazy initialization_). For the case of attributes, their value is set to the default value specified by the plugin upon initialization.
When trying to access a component or attribute that was not introduced by a plugin before, either by trying to access components of a plugin that was not loaded, or by providing a wrong name of component or attribute, an exception is thrown.

## Plugin System

FiVES core is a very simple and simple. The main functionality should be provided by the plugins. Typically plugins introduce new component and attribute definitions for entities as well as implement the logic that is associated with them. However, it is valid to have a plugin that only defines some components and attributes or a plugin that only adds additional functionality.
Plugins are loaded during the startup routine of the server. Once the server has started, all resources provided by the plugins, i.e. component and attribute definitions as well as newly introduced KIARA services, are immediately available.

### Loading Plugins

During the startup, FiVES automatically loads all plugins that are contained in the FiVES plugin folder. This folder can be specified in the configuration file (Fives.exe.config). Plugins are not loaded in any specific order. If there are any dependencies between plugins that demand for one plugin to be loaded before another, this dependency must be specified in the code of the plugin (see next section on how to write plugins). If loading a plugin fails for any reason, its capabilities are not available for the running server. A failing plugin, however, will not influence any of the other plugins, unless they depend on the failed plugin.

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
* GetName: Should return name of the Plugin.
* GetDependencies: Should return a list of all names of plugins that this plugin depends on.
* Initialize: Should be used to initialize the plugin. When this function is called all other dependent plugins will be already initialized.

Note that there is no protection or detection of circular dependencies of the plugins. It is up to the
developers to ensure that there are no such dependencies. If such a dependency loop is present, none of these plugins will be initialized. Similarly, if a plugin depends on another plugin that is never initialized or loaded, the first plugin will never be initialized either

### Defining new Components

Plugins introduce new Components by creating component's definition and then registering it with the _ComponentRegistry_. A component definition defines a set of attributes that form the component by specifying the attributes' types, names and optional default value. Attributes can be of any standard type that supports _IConvertible_ interface. When the default value is omitted, a default value _default(T)_ will be used instead, where _T_ is the type of the attribute

<pre>
    ComponentDefinition meshResource= new ComponentDefinition("meshResource");  // create new component
    meshResource.AddAttribute<string>("uri");  // add a string attribute "uri" with default value default(string), which is null
    meshResource.AddAttribute<bool>("visible", true);  // add a bool attribute "visible" of type bool with default value true
    ComponentRegistry.Instance.Register(meshResource);  // register component
</pre>

As soon as the new component is registered, it can be accessed along with it's attributes via the square bracket operator as described above.

TODO: Explain upgrading components.

## Network synchronization

### KIARA Services

FiVES provides its capabilities to the clients via ClientManager plugin which exposes them as a set of KIARA functions. Clients can use these functions to send data to the server and/or to registers callbacks for updates from the server. The interface may be extended by other plugins who may register their extensions via ClientManager's API (see _ClientManagerPlugin.ClientManager.RegisterClientService_). For a list of services and functions that are currently implemented in FiVES, please have a look at the documentation of the [[KIARA-Service-Interface]].