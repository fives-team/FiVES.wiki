# Server
![FiVES Server Architecture](https://raw.githubusercontent.com/rryk/FiVES/develop/Docs/FivesArch_reworked.png)

## Core

All logic to include plugins to FiVES as well as the current world state described via the ECA model are contained in the core.

Basically, the server core consists of three building blocks:
* The _World_ that contains all Entities
* The _Plugin Manager_ that loads Plugins at server startup time. Please refer to the chapter on the [Plugin System](https://github.com/rryk/FiVES/wiki#plugin-system) for further explanation
* The _Component Registry_ that maintains Component Definitions, describing which sets of attributes of what type can be accessed on each Entity. Please refer to the chapter [World Representation](https://github.com/rryk/FiVES/wiki#world-representation) for a detailed description of the role of components.

To maintain flexibility to adapt easily adapt FiVES to the use-case of your choice, FiVES core does not implement any domain specific logic, such as providing data for 3D rendered resources or movement - imagine your virtual environment should run completely in 2D sprites or even text only, then you would have to circumvent the 3D mechanics of the core to make your world run.

## Plugins

Plugins are the measure to add domain-specific logic to your FiVES application. Please refer to the [[Plugin Development Guidelines]] for a step-by-step tutorial of how write a new Plugin for FiVES.
Plugins are provided as .dll and loaded automatically when the server starts up, once they are copied to FiVES' plugin folder. To simplify re-use of plugins and avoid writing redundant code, FiVES provides a concept of _Plugin Dependencies_ and _Component Dependencies_. If a plugin depends on another plugin or a specific component, the depending plugin is not loaded to the application, if the dependency cannot be resolved.

_Example 1_ : _Motion_ makes use of a Game Loop and subscribes to this loop's Tick events to re-compute entity positions based on velocity values. Instead of implementing its own Game Loop, it _depends_ on the _EventLoop_ plugin. If _EventLoop_ plugin cannot be found or loaded for any reason, _Motion_ will fail to initialize and not be added to the running application

_Example 2_ : _StaticScenery_ introduces rendered static scenery for the world. It thus needs attributes to carry a 3D mesh. Attributes for this are contained in the _mesh_ component of _Renderable_ plugin. Thus, _StaticScenery_ depends on the **Component** _mesh_. Note that this is no specific plugin dependency. The _mesh_ component could be introduced from any plugin, however, if no plugin registers a _mesh_ component, _StaticScenery_ will fail to initialize and not be added to the running application

The FiVES repository already comes with a set of plugins to choose from. Please refer to the individual Plugin Documentation documents that are linked from the main [[Wiki|Home]]