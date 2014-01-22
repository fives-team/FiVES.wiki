# KeyframeAnimation

KeyframeAnimation adds interfaces and functionality to synchronize key frame animations between clients. Updating the key frames can either be done by each client individually, invoked by a single message to them, or on the server which in turn then sends the updated key frame values to clients. The plugin supports multiple animations per entity, referenced by name, and invoking animation playback with different parameters for speed, cycles and key ranges

## Dependecies

### Plugin Dependencies
* *EventLoop* : Used to continuously update key frames on server side
* *ClientManager*: Used to register KIARA service interface for client synchronization

### Component Dependencies
_None_
## API

### Components
**animation** :
* _animationKeyframes_ : Current key frame values encoded in single string

### Static Functions
No Functions for external use yet

## Service Interface
<pre>
  animation.startServersideAnimation (string, string, float, float, int, float)
  animation.stopServersideAnimation (string, string)
  animation.startClientsideAnimation (string, string, float, float, int, float)
  animation.stopClientsideAnimation (string, string)
  animation.notifyAboutClientsideAnimationStart (string, string, float, float, int, float)
  animation.notifyAboutClientsideAnimationStop (string, string) 
</pre>

* **animation.startServersideAnimation** : Starts playback of a key frame animation on server side. Parameters are: entity guid, animation name, start frame, end frame, number of cycles, speed
* **animation.stopServersideAnimation** : Stops Playback of server side animation. Parameters are: entity guid, animation name
* **animation.startClientsideAnimation** : Starts playback on client side. Triggers a notification of clients to start animations locally. Parameters like for server side
* **animation.stopClientsideAnimation** : Stops playback on client side. Triggers a notification of clients to stop animations locally. Parameters like for server side
* **animation.notifyAboutClientsideAnimationStart** : Function clients can register to via callback to receive notification of client-side animation start. Parameters like for startAnimation service functions.
* **animation.notifyAboutClientsideAnimationStop** : Function clients can register to via callback to receive notification of client-side animation stop. Parameters like for stopAnimation service functions.
