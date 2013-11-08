This page will contain the list of functions exposed by the server to the client and vice versa. It should be updated whenever interface changes. Functions below are grouped by the part which implement them (server or client) and grouped by the service. Full name of functions are composed as _<service-name>.<function-name>_, e.g. _kiara.implements_.

## Server functions (to be called by client)

### Type definitions

<pre>
// Represents a vector or a position.
struct Vector {
  float x;
  float y;
  float z;
}

// Represents a quaternion. (x,y,z) - imaginary (vector) part, w - real part.
struct Quat {
  float x;
  float y;
  float z;
  float w;
}

// A packed information about an entity.
struct EntityInfo {
    string guid;
    string meshURI;
    bool meshVisible;
    Vector position;
    Quat orientation;
    Vector scale;
}
</pre>

### Service _kiara_

<pre>
// Accepts an array of `services` and returns an array of boolean values, which indicate for each service if it's
// supported by the server or not. Note that this function may return different values depending on whether the user is
// authenticated or not - see auth.login for more details.
bool[] implements(string[] services);
</pre>

### Service _location_

<pre>
// Updates `position` of an entity with a given `guid` by a client that registered with 'sessionID'. Unix `timestamp` should represent a point in
// time when this position was valid.
void updatePosition(string sessionID, string guid, Vector position, int timestamp);

// Updates `orientation` of an entity with a given `guid` by a client that registered with 'sessionID'. Unix `timestamp` should represent a point in
// time when this orientation was valid.
void updateOrientation(string sessionID, string guid, Quat orientation, int timestamp);

</pre>

### Service _editing_

<pre>
// Creates an entity at position (x, y, z).
void createEntityAt(float x, float y, float z);
</pre>

### Service _mesh_

<pre>
// Registers a `callback` that will be invoked on changes to visibility of entity with a given `guid`.
void notifyAboutVisibilityUpdates(string guid, Action<bool> callback);
</pre>

### Service _motion_

<pre>
// Updates `velocity` vector and `rotVelocity` of an entity's with a given `guid`. Unix `timestamp` should represent a
// point in time when this position was valid.
void update(string guid, Vector velocity, Quat rotVelocity, int timestamp);
</pre>

### Service _auth_

<pre>
// Attempts to authenticate the user with `login` and `password` on the server. Returned value is a session key. This
// will extend the set of services provided by the server and change results of the `kiara.implements` function.
// Currently, only `auth.login` and `kiara.implements` are available to the user prior to a successful authentication,
// but other functions may be added later.
string login(string login, string password);
</pre>

### Service _objectsync_

<pre>
// Returns a list of all entities on the server.
EntityInfo[] listObjects();

// Registers a `callback` that will be invoked when new entities are created in the world.
void notifyAboutNewObjects(string sessionKey, Action<bool> callback);

// Registers a `callback` that will be invoked when new entities are removed from the world.
void notifyAboutRemovedObjects(string sessionKey, Action<bool> callback);

// Registers a `callback` that will be invoked when entities have changed
private void NotifyAboutObjectUpdates(string sessionKey, Action< List<ClientManager.ClientUpdateQueue.UpdateInfo>> callback)
</pre>

### Service _avatar_

<pre>
// Lets a connected client query the guid of the entity that was created for the avatar
string setAvatarEntityGuid(string sessionKey);

// Changes the appearance of the avatar by replacing the `meshURI` and `scale` in respective entity.
void changeAppearance(string sessionKey, string meshURI, Vector scale);

// Initiates a motion of the avatar entity with the specified velocity
void startAvatarMotionInDirection(string sessionKey, Vector velocity);

// Sets the move speed of a forward- or backward motion (positive amount for forward, negative for backward)
void setForwardBackwardMotion(string sessionKey, float amount);

// Sets the move speed of a left- or right motion
void setLeftRightMotion(string sessionKey, float amount);

// Initiates a spin of the avatar around a provided axis
void setAvatarSpinAroundAxis(string sessionKey, Vector axis, float angle);
</pre>

## Client functions (to be called by server)
Currently we have no client functions. Reverse communication is achieved via callbacks.
