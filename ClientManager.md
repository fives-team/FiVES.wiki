# ClientManager

_Manages connected clients and their API._

## Dependecies

### Plugin Dependencies
* *KIARA* : _Used to communicate with the clients._
* *Auth* : _Used to authentication clients._

### Component Dependencies
* _position_
* _orientation_
* _scale_
* _meshResource_

## API

```cs
public class ClientManager
{
    public static ClientManager Instance;

    /// <summary>
    /// Registers the client service.
    /// </summary>
    /// <example>
    /// RegisterClientService("editing", new Dictionary<string, Delegate> {
    ///   {"createObject", (Func<Location, MeshData, string>)CreateObject},
    ///   {"deleteObject", (Action<string>)DeleteObject},
    /// };
    /// </example>
    /// <param name="serviceName">Service name.</param>
    /// <param name="methods">Methods (a map from the name to a delegate).</param>
    /// <param name="requireAuthentication">If set to <c>true</c> require clients to authenticate.</param>
    public void RegisterClientService(string serviceName, bool requireAuthentication,
                                        Dictionary<string, Delegate> methods);

    /// <summary>
    /// Registers the client method.
    /// </summary>
    /// <example>
    /// RegisterClientMethod("login", (Func<string,string,bool>)LoginToServer, false);
    /// </example>
    /// <param name="methodName">Method name.</param>
    /// <param name="handler">Delegate with implementation.</param>
    /// <param name="requireAuthentication">If set to <c>true</c> require clients to authenticate.</param>
    public void RegisterClientMethod(string methodName, bool requireAuthentication, Delegate handler);

    /// <summary>
    /// Calls the provided callback when a new client is connected. The connection to the new client is passed as a
    /// parameter for the callback.
    /// </summary>
    /// <param name="callback">The callback to be called.</param>
    public void NotifyWhenAnyClientAuthenticated(Action<Connection> callback);
}
```

## Service Interface

See services `kiara`, `auth`, `objectsync` in [[KIARA Service Interface]].