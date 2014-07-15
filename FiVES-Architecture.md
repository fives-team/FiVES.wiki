# Server
![FiVES Server Architecture](https://raw.githubusercontent.com/rryk/FiVES/develop/Docs/FivesArch_reworked.png)

## Core

All logic to include plugins to FiVES as well as the current world state described via the ECA model are contained in the core.

Basically, the server core consists of three building blocks:
* The _World_ that contains all Entities
* The _Plugin Manager_ that loads Plugins at server startup time. Please refer to the chapter on the [Plugin System](https://github.com/rryk/FiVES/wiki#plugin-system) for further explanation
* The _Component Registry_ that maintains Component Definitions, describing which sets of attributes of what type can be accessed on each Entity. Please refer to the chapter [World Representation](https://github.com/rryk/FiVES/wiki#world-representation) for a detailed description of the role of components.