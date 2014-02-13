# Scripting

_Implements scripting support on the server based on V8 engine._

## API

```cs
public class Scripting
{
    public static Scripting Instance;

    /// <summary>
    /// Registers a new global object in the script context. The fields and methods of the new object correspond to the 
    /// passed C# object.
    /// </summary>
    /// <param name="name">Name of the global object.</param>
    /// <param name="csObject">Corresponding C# object.</param>
    public void RegisterGlobalObject(string name, object csObject);

    /// <summary>
    /// Adds a new handler which is invoked each time a new context is create, which happens every time a new scripted
    /// object is discovered.
    /// </summary>
    /// <param name="handler">Handler to be invoked.</param>
    public void AddNewContextHandler(Action<IJSContext> handler);
```

### Components
**scripting** :
* ownerScript: string, contains the script to be executed on the owner client
* serverScript: string, contains the script to be executed on the server
* clientScript: string, contains the script to be executed on the client

## Additional Notes

This plug-in is still incomplete and much needs to be done to fully implement a scripting system. In particular, we need to add support for custom scripting events and defined scripting API both on server and client.