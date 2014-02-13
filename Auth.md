# Auth

_Performs the authentication of the connected clients._

## Dependecies

### Plugin Dependencies
* *KIARA* : _`Connection` class is used as parameter to identify the authenticating client_

## API

```cs
public class Authentication
{
    public static Authentication Instance;

    /// <summary>
    /// Authenticate the user with a specified <paramref name="login"/> and <paramref name="password"/>. Returns
    /// the associated security token as GUID. If authentification fails, Guid.Empty is returned.
    /// </summary>
    /// <param name="connection">Client connection.</param>
    /// <param name="login">Login.</param>
    /// <param name="password">Password.</param>
    /// <returns>True on successful authentication, false otherwise.</returns>
    public bool Authenticate(Connection connection, string login, string password);

    /// <summary>
    /// Returns login name for a given connection.
    /// </summary>
    /// <returns>The login name or null if such a connection is not registered.</returns>
    /// <param name="connection">Client connection.</param>
    public string GetLoginName(Connection connection);
}
```

## Additional Notes

This plug-in was originally planned to be used for both authentication and authorization, hence the "Auth" name. However, it turns out that authorization requires the knowledge of the subject in question to define permissions and the like, therefore this plug-in does only authentication for now and should be renamed into "Authentication".