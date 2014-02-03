# Location

Introduces Components to define position and orientation of an entity in 3D world space.

## Dependecies
No Dependencies

## API

### Components
**position** :
* x
* y
* z

Describes the position of an entity as 3D Vector

**orientation** : 
* x
* y
* z
* w

Describes the orientation of an entity as Quaternion

### Events

N / A

### Static Functions
N / A

Changes to values introduced by Location plugin are made directly in the ECA

## Service Interface
<pre>
  location.updatePosition (string, Vector, int)
  location.updateOrientation (string, Quat, int)
</pre>

* **location.updatePosition** : Updates the position of an entity. Arguments are *(1) entity guid*, *(2) new position*, *(3) timestamp*
* **location.updateOrientation** : Updates the orientation of an entity. Arguments are *(1) entity guid*, *(2) new orientation*, *(3) timestamp*
