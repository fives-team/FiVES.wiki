This is a set of proposed interfaces for the new generation plug-ins. These interfaces are designed with testability and separation of interface and implementation in mind.

For testability, all methods, properties, events and other mockable members are defined within interfaces. Global objects are defined as fields in static classes which allows to replace them with mocks in the `[Setup]` phase of the test and restore in the `[TearDown]` phase. To further improve testability we should consider implementing some easy-to-use component mocking mechanism, however, this requires further research.

To ensure that implementation is correctly separated from the interface, the following code must compile without any implementation code including stubs like `void Method(...) { }` or `SomeType Method(...) { return null; }`. Additionaly only interfaces, delegate definitions and static classes may be used.

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FIVES_NewPlugins
{
    #region KIARA (incomplete)

    // Plug-in depedencies: none.
    // Component dependencies: none.

    public interface IFuncCall
    {
        IFuncCall OnSuccess<T>(Action<T> handler);
        IFuncCall OnSuccess(Action handler);
        IFuncCall OnException(Action<Exception> handler);
        IFuncCall OnError(Action<string> handler);

        // Perhaps also:
        //   OnCompleted = OnSuccess + OnException + OnError
        //   OnFailure = OnException + OnError
        //   OnResult = OnSuccess + OnException

        // Maybe add events:
        //   event EventHandler<SuccessEventArgs> Succeeded;
        //   event EventHandler<ExceptionEventArgs> ThrownException;
        //   event EventHandler<ErrorEventArgs> CausedError;
        //   event EventHandler Completed;
        //   event EventHandler Failed;
        //   event EventHandler ReturnedResult;

        T Wait<T>(int millisecondsTimeout = -1);
        void Wait(int millisecondsTimeout = -1);
    }

    public delegate IFuncCall FuncWrapper(params object[] args);

    public interface IConnection
    {
        FuncWrapper this[string name] { get; }

        void LoadIDL(string uri);

        void RegisterFuncImplementation(string funcName, Delegate handler, string typeMapping = "");
        FuncWrapper GenerateFuncWrapper(string funcName, string typeMapping = "");

        bool GetProperty(string name, out object value);
        bool SetProperty(string name, object value);

        void Disconnect();

        event EventHandler Closed;
    }

    #endregion

    #region ClientManager

    // Plug-in depedencies: KIARA, Authentication.
    // Component dependencies: none.

    // An interface implemented by the client object.
    public interface IAuthenticatedClient
    {
        // Connection to the client. Interface declared in KIARA.
        IConnection Connection { get; }

        // User account for the client. Interface declared in Authentication.
        IUserAccount UserAccount { get; }
    }

    public class ConnectionEventArgs : EventArgs
    {
        public ConnectionEventArgs(IConnection connection)
        {
            Connection = connection;
        }

        public IConnection Connection { get; private set; }
    }

    public class ClientEventArgs : EventArgs
    {
        public ClientEventArgs(IAuthenticatedClient client)
        {
            Client = client;
        }

        public IAuthenticatedClient Client { get; private set; }
    }

    // An interface to keep track of connected clients and their state.
    public interface IClientList
    {
        // Keeps a list of the authenticated clients.
        IEnumerable<IAuthenticatedClient> AuthenticatedClients { get; }

        // Events to keep track of client status changes.
        event EventHandler<ConnectionEventArgs> Connected;
        event EventHandler<ClientEventArgs> Authententicated;
        event EventHandler<ConnectionEventArgs> Disconnected;
    }

    // An interface to manage functions exposed to the client.
    public interface IClientAPI
    {
        // Registers a named service with a set of methods. Clients invoke functions as "serviceName.methodName". When
        // last parameter is set to true, the service is only available to the authenticated clients.
        void RegisterService(string serviceName, IDictionary<string, Delegate> methods,
            bool requireAuthentication = true);
    }

    public static class ClientManager
    {
        public static IClientList List;
        public static IClientAPI API;
    }

    #endregion

    #region Authentication

    // Plug-in depedencies: KIARA.
    // Component dependencies: none.

    // Interface of an object that represents a user account.
    public interface IUserAccount
    {
    }

    // Callback used to report authentication results. If the authentication has failed, the authenticatedUser will be set
    // to null. The clientConnection parameter is the same which was passed to the Authenticate method.
    public delegate void AuthenticationCallback(IConnection clientConnection, IUserAccount userAccount);

    // An interface to authenticate connected clients.
    public interface IAuthentication
    {
        // Method which starts authentication process. When the authentication is complete, the callback is invoked.
        void Authenticate(IConnection clientConnection, AuthenticationCallback callback);
    }

    public static class Authentication
    {
        public static IAuthentication Instance;
    }

    #endregion

    #region ClientSync

    // Plug-in depedencies: ClientManager.
    // Component dependencies: none.

    // Synchronization mechanism used for synchronizing attributes fo the component.
    public interface ISyncMechanism
    {
        // This should be extended to allow third-party plug-ins implement their own synchronization mechanisms, such
        // as last-reliable mechanism. However, we need to do futher research and implement the ClientSync plug-in to
        // know how to design this interface.
    }

    // Policy applied to the component.
    public interface ISyncPolicy
    {
        // Relative priority of the component.
        int Priority { get; }

        // Synchronization mechanism.
        ISyncMechanism Mechanism { get; }
    }

    // Collection of component synchronization policies.
    public interface ISyncPolicyCollection
    {
        // Access or set component synchronization policy.
        ISyncPolicy this[string componentName] { get; set; }

        // Creates an object implementing ISyncPolicy interface with a given priority and mechanism.
        ISyncPolicy Create(int priority, ISyncMechanism mechanism);
    }

    public static class ClientSync
    {
        // Collection for the component policies.
        public static ISyncPolicyCollection Policies;

        // Default policy applied for components which are not present in the Policies collection.
        public static ISyncPolicy DefaultPolicy;

        // Pre-defined synchronization mechanisms.
        public static ISyncMechanism ReliableMechanism;
        public static ISyncMechanism UnreliableMechanism;
    }

    #endregion

    #region Avatar

    // Plug-in depedencies: ClientManager.
    // Component dependencies: none.

    // No plug-in API.

    #endregion

    #region Animation

    // Plug-in depedencies: ClientManager, EventLoop.
    // Component dependencies: none.

    // No plug-in API.

    #endregion

    #region EventLoop

    // Plug-in depedencies: none.
    // Component dependencies: none.

    // Method invoked to progress a simulation.
    public delegate void ProgressFunc(TimeSpan timeSinceLastTickMs);

    // Represents a running simulation.
    public interface ISimulation
    {
        ProgressFunc ProgressFunc { get; }
        float IntervalMs { get; }
    }

    public interface IEventLoop
    {
        // Starts a simulation running at a specified rate.
        ISimulation StartSimulation(ProgressFunc progressFunc, float intervalMs);

        // Stops a running simulation.
        void StopSimulation(ISimulation runningSimulation);
    }

    public static class EventLoop
    {
        public static IEventLoop Instance;
    }

    #endregion

    #region Motion

    // Plug-in depedencies: EventLoop.
    // Component dependencies: none.

    // No plug-in API.

    #endregion

    #region TODO: Physics
    #endregion

    #region Authoring (former Editing)

    // Plug-in depedencies: ClientManager.
    // Component dependencies: none.

    // No public API.

    #endregion

    #region Scripting

    // Plug-in depedencies: none.
    // Component dependencies: none.

    // Represent a scripting context.
    public interface IJSContext
    {
        // Executes a script. Computed value is converted to a C# object and returned.
        object Execute(string script);
    }

    public class JSContextEventArgs : EventArgs
    {
        public JSContextEventArgs(IJSContext context)
        {
            Context = context;
        }

        public IJSContext Context { get; private set; }
    }

    // Interface to allow modifying scripting environment for the server scripts.
    public interface IScripting
    {
        // Registers a new global object available to the server scripts.
        void RegisterGlobalObject(string name, object nativeObject);

        // Event is invoked when a new context is created for an entity with server script. Script will already contain
        // all configured global objects. This can be used to perform advanced context initialization.
        event EventHandler<JSContextEventArgs> CreatedContext;
    }

    public static class Scripting
    {
        public static IScripting Instance;
    }
    
    #endregion

    #region Persistence

    // Plug-in depedencies: none.
    // Component dependencies: none.

    // Collection which allows to provide and access custom data which must be persisted.
    public interface ICustomDataCollection
    {
        object this[string key] { get; set; }
    }

    public static class Persistence
    {
        public static ICustomDataCollection CustomData;
    }

    #endregion

    #region Scalability

    // Plug-in depedencies: KIARA.
    // Component dependencies: none.

    // No plug-in API.

    #endregion

    #region Terminal

    // Plug-in depedencies: none.
    // Component dependencies: none.

    public interface ICommandInfo
    {
        string ShortHelp { get; }
        string LongHelp { get; }
        bool Interactive { get; }
        Action<string> Handler { get; }
        IEnumerable<string> Aliases { get; }
    }

    public interface ITerminal
    {
        // Use these methods instead of the Console.Write* to allow correct handling of the terminal command line.
        void WriteLine();
        void WriteLine(string line);

        // List of registered commands. Returned command infos are read only.
        IEnumerable<ICommandInfo> RegisteredCommands { get; }

        // Creates new command info.
        ICommandInfo CreateCommandInfo(string shortHelp, string longHelp, bool interactive, Action<string> hnadler,
            IEnumerable<string> aliases);

        // Registers a new command.
        void RegisterCommand(string name, ICommandInfo commandInfo);
    }

    public static class Terminal
    {
        public static ITerminal Instance;
    }

    #endregion
}
```