# Avatar

Adds 3D avatars to the world that represent connected users

## Dependecies

### Plugin Dependencies
* *Auth* : Used to relate an avatar to an authenticated user account
* *ClientManager* : Used to create avatars for connected clients and synchronize their states to other 
clients
* *KIARA*: Used to access connection states and parameters of connected users to update avatar states accordingly


### Component Dependencies
* _meshResource_ : For reference to 3D view used to render the avatar
* _scale_ : To change the visual appearance of the avatar concerning size
* _velocity_ : To express motion of the avatar in the world
* _rotVelocity_ : To express spin of the avatar

## API

### Components
**avatar** :
* _userLogin_

Connects the entity representing the avatar to the user that is represented by it

### Events
N/A

### Static Functions
N/A

## Service Interface
<pre>
    avatar.getAvatarEntityGuid (Connection, _returns_: string)
    avatar.changeAppearance (Connection, string, Vector)
    avatar.startAvatarMotionInDirection (Connection, Vector)
    avatar.setAvatarForwardBackwardMotion (Connection, float)
    avatar.setAvatarLeftRightMotion (Connection, float)
    avatar.setAvatarSpinAroundAxis (Connection, Vector, float)
</pre>

* **avatar.getAvatarEntityGuid** : Returns the Guid of an entity that constitutes the avatar for the specified connection
* **avatar.changeAppearance** : Changes the appearance of an avatar by setting a new meshURI and scale for the specified connection
* **avatar.startAvatarMotionInDirection** : Invokes a motion in the specified direction in local coordinates of the avatar entity
* **avatar.setAvatarForwardBackwardMotion** : Sets the magnitude of forward / backward motion of an avatar in local coordinates. Positive value will result in forward, negative value in backward motion.
* **avatar.setAvatarLeftRightMotion (Connection, float)** : Sets the magnitude of left / right motion of an avatar in local coordinates.
* **avatar.setAvatarSpinAroundAxis** : Specifies rotation axis and angle of rotational velocity for the avatar of the specified connection
