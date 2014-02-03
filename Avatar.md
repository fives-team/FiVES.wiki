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
  service.function_1 (signature)
  service.function_2 (signature)
</pre>

* **service.function_1** : _Enter description of service function 1 here_
* ...
