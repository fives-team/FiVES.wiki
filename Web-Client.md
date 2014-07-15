# Web Client Architecture

![Web Client Architecture](https://raw.githubusercontent.com/rryk/FiVES/develop/Docs/client_layout.png)

FiVES comes with a sample implementation of a browser-based Web-client. The client is implemented entirely in JavaScript and uses [XML3D](http://www.xml3d.org) for 3D graphics. However, FiVES is designed to synchronize between any client that implements the [[KIARA Service Interface]], independent of the choice of programming language or platform. You may also write a plugin to provide synchronization logic other than FiVES' KIARA synchronization.

## World Representation

The Web-client mirrors the world representation that is introduced by the core on client side. When the client connects to the server, it receives the current World state in terms on Entity objects that are then maintained in the Entity Registry. Having established the connection once, the client continuously receives updates for specific entities from the server, and updates the changed attributes of updated entities accordingly.

## Plugin- and Event-System

Similar to FiVES server, the JavaScript Web-Client provides a basic plugin system. Code that implements a server-side plugin on the client side should be contained in one or more separate JavaScript-File and add its JavaScript-Object to the _FIVES.Plugins_ namespace, e.g. _FIVES.Plugins.Motion_.

For inter-plugin communication and communication with the core, the Web-Client introduces a small set of events for plugins to use:

* **onConnectionEstablished()** : Fired as soon as the client successfully connected to the server. This is the very first connection handshake _before_ any authentication is performed.
* **onEntityAdded(_entity_)** : Fired as soon as the client receives information about a new entity from the server
* **onComponentUpdate(_entity_, _componentName_, _attributeName_)** : Fired as soon as the client receives information about attribute updates in a component of an entity. When the event is fired, the updated values are already contained in the entity JavaScript object.
* **onEntityGeometryCreated(_entity_)** : Fired as soon as creation of Entity Geometry has finished.

All functions to register to events are contained in the _FIVES.Events_ namespace.