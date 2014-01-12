# Motion
Introduces capabilities to express motion of entities in the world. Based on the velocity attributes introduced by this plugin, server side computations update position and orientation values of moving entities periodically.


## Dependecies

### Plugin Dependencies
* *EventLoop* : Registers to EventLoop's _TickFired_ event for the periodical position and orientation updates

### Component Dependencies
* position
* orientation

## API

### Components
**velocity** :
* x
* y
* z

Expresses entity's velocity as 3-dimensional vector in object coordinates. For periodical position updates, velocity is transformed in world space and added to the entity's position

**rotVelocity** : 
* x
* y
* z
* r

Expresses entity's rotational velocity via a 3 dimensional vector in object space as axis and an angular value r in radiants. For periodical updates, the axis is transformed to world space, and the rotation defined by the axis and angle is added to the current orientation of the entity.

### Events
N/A

### Static Functions
N/A

## Service Interface

<pre>
  motion.update (string guid, Vector velocity, Quat rotVelocity, int timestamp)
</pre>

* **motion.update** : Updates values for _velocity_ and _rotVelocity_ of entity with guid _guid_. Periodical updates of position and orientation are invoked autmatically as soon as velocity or rotVelocity have non-zero values. _timestamp_ is not used yet

