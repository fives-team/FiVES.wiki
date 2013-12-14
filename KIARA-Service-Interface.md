This page will contain the list of functions exposed by the server to the client and vice versa. It should be updated whenever interface changes. Functions below are grouped by the part which implement them (server or client) and grouped by the service. Full name of functions are composed as `<service-name>.<function-name>`, e.g. `kiara.implements`.

## Server functions (to be called by client)

### Type definitions

```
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
```

### Service _kiara_

```
// Accepts an array of `services` and returns an array of boolean values, which indicate for each service if it's
// supported by the server or not. Note that this function may return different values depending on whether the user is
// authenticated or not - see auth.login for more details.
bool[] implements(string[] services);
```

### Service _location_

```
// Updates `position` of an entity with a given `guid` by a client that registered with 'sessionID'. Unix `timestamp` should represent a point in
// time when this position was valid.
void updatePosition(string sessionID, string guid, Vector position, int timestamp);

// Updates `orientation` of an entity with a given `guid` by a client that registered with 'sessionID'. Unix `timestamp` should represent a point in
// time when this orientation was valid.
void updateOrientation(string sessionID, string guid, Quat orientation, int timestamp);

```

### Service _editing_

```
// Creates an entity at position (x, y, z).
void createEntityAt(float x, float y, float z);
```

### Service _motion_

```
// Updates `velocity` vector and `rotVelocity` of an entity's with a given `guid`. Unix `timestamp` should represent a
// point in time when this position was valid.
void update(string guid, Vector velocity, Quat rotVelocity, int timestamp);
```

### Service _auth_

```
// Attempts to authenticate the user with `login` and `password` on the server. Returned value is a session key. This
// will extend the set of services provided by the server and change results of the `kiara.implements` function.
// Currently, only `auth.login` and `kiara.implements` are available to the user prior to a successful authentication,
// but other functions may be added later.
string login(string login, string password);
```

### Service _objectsync_

```
// Returns a list of all entities on the server.
EntityInfo[] listObjects();

// Registers a `callback` that will be invoked when new entities are created in the world.
void notifyAboutNewObjects(string sessionKey, Action<bool> callback);

// Registers a `callback` that will be invoked when new entities are removed from the world.
void notifyAboutRemovedObjects(string sessionKey, Action<bool> callback);

// Registers a `callback` that will be invoked when entities have changed
void notifyAboutObjectUpdates(string sessionKey, Action<List<ClientManager.ClientUpdateQueue.UpdateInfo>> callback)
```

### Service _avatar_

```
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
```

## Client functions (to be called by server)
Currently we have no client functions. Reverse communication is achieved via callbacks.

## Server-to-Server functions (Scalability plugin)

### Service _scalability_

```
struct AttributeSyncInfo {
    i64 LastTimestamp;
    string LastSyncID;
    any LastValue;
}

struct AttributePath {
    string ComponentName;
    string AttributeName;
}

struct EntitySyncInfo {
    map<AttributePath, ComponentSyncInfo> Components;  // FIXME: there is no map in KIARA, find out what should be here
}

struct AttributeDef {
    string Guid;
    string Name;
    any DefaultValue;
    string Type;  // contains AssemblyQualifiedName of the type
}

struct ComponentDef {
    string Guid;
    string Name;
    array<AttributeDef> AttributeDefs;
}

service scalability {
    // Called by client on the server to initiate communication. Transmits the client's SyncID to server and signals
    // that all other methods of the interface have been registered and ready to be called.
    void clientHandshake(string clientSyncID);

    // Called by the server on the client in response to clientHandshake. Transmits the server's SyncID to server and
    // signals that all other methods of the interface have been registered and ready to be called.
    void serverHandshake(string serverSyncID);

    // Called to notify that an entity has been added to the caller's world. Receiving side should create a new entity
    // if it isn't present in the world and use provided initialSyncInfo as a starting sync info. If the entity exists
    // already, this message should be processed as changeAttributes, where each individual attribute of an entity is
    // synchronized.
    // @param guid Guid of the added entity.
    // @param syncInfo Initial sync info of the added entity.
    void addEntity(string guid, EntitySyncInfo initialSyncInfo);

    // Called to notify that an entity has been removed from the caller's world. If the entity is not present on the
    // receiving side, this messages should be ignored (except relay nodes, which still should relay it further).
    // @param guid Guid of the removed entity.
    void removeEntity(string guid);

    // Called to notify that a set of entity's attributes has been modified in the caller's world. The receiving side
    // should process each attribute and update local attributes where necessary.
    // @param guid Guid of the affected entity.
    // @param changedAttributes Collection of the affected attributes with their sync info.
    void changeAttributes(string guid, EntitySyncInfo changedAttributes);

    // Called to notify the other parties that a plugin handling given component definition has been loaded remotely.
    // The receving side should register the component locally and remove this component from the deferred plugins'
    // dependencies.
    // @param definition Component definition.
    void registerComponentDefinition(ComponentDef definition);

    // Returns the current time on the remote server. Used to estimate time different between servers.
    DateTime getTime();
}
```