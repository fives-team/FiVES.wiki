Welcome to the FiVES wiki!

## Plugin System

FiVES core is a very slim and simple application. The main functionality is provided by plugins. Plugins both introduce new components and attributes that can be accessed on entities, and implement a piece of logic to enhance the capabilities of the FiVES system.
Plugins are loaded during the startup routine of the server. Once the server is running, all resources provided by the plugins, i.e. component and attribute definitions as well as newly introduced KIARA services, are immediately available.

## Network synchronization

### KIARA Services

FiVES exposes a set of functions to KIARA. Clients use these functions to send data to the server and register to receive updates from the server. For a list of services and functions that are currently implemented in FiVES, please have a look at the documentation of the [[KIARA-Service-Interface]].