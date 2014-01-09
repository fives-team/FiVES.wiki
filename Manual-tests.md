## Testing

Before committing or merging into develop branch one must run automatic unit tests on the server and perform the following manual testing steps on the client. Only commit if all tests pass. In the future we plan to replace manual tests on the client with some automated testing framework. For merges to the master branch (release) all tests must pass in both Release and Debug, both using Mono and .NET runtimes (on Windows), both in Linux and Windows.

app.config of Project FIVES (main project) has to be adapted in Line *5*, according to the used runtime:

For Microsoft .Net:

`<section name="nhibernate_nlog" type="System.Configuration.NameValueSectionHandler"/>`


For Mono .Net:

`<section name="nhibernate_nlog" type="System.Configuration.NameValueSectionHandler, System"/>`


### Test 1

**Steps:**
 
1. Start the server
2. Open the web-page
3. Login with username "test" and any password
4. Reload the page
5. Login with username "test" and any other password
6. Reload the page
7. Login with a random username (that was never previously used on the server)

**Expected outcome:** The login window should disappear shortly after each login.

### Test 2

**Steps:**

1. Start the server
2. Open the web-page
3. Login with username "1"
4. Open the web-page in a second window
5. Login with username "2"
6. Select "Create / Random Entities" in client "1"

_Additional steps with **Avatar** Plugin loaded_:

7. Move around in Client 1 using W, A, S, D control
8. Move around in Client 2 using W, A, S, D control

_Additional steps with **Persistence** Plugin loaded_ (ignore):

9. Stop and restart the server
10. Open a new browser window and log in as user 3

_Additional steps with **both** plugins loaded_ (ignore):

11. Open 2 browser windows and log in as user 1 and 2 respectively

**Expected outcome:** The created entities should appear synchronously in both clients.

_With **Avatar** Plugin loaded_: The motion of the controlled avatar is displayed synchronously in the other client.

_With **Persistence** Plugin loaded_: The scene state displayed in Client 3 should be the same as still visible in Client 3 from before the server restart.

_With **both** plugins loaded_ : Client 1 and 2 should display the same scene state as during their log off (i.e. same position and orientation of avatars as still visible in the old browser instances for client 1 and 2)


### Test 3

**Steps:**

1. Run `FirstShouldSetupDatabase` test in `Persistance` plugin (to clean up any entities remaining from previous tests)
2. Start the server
3. Open the build directory for the NativeClient project ([root]/Binaries/[platform]/)
4. Edit the NativeClient.exe.config: set EnableRotation and EnableMovement to true
5. Start the NativeClient.exe
6. Edit the NativeClient.exe.config: set EnableRotation and EnableMovement to false
7. Start the NativeClient.exe
8. Close first instance of the NativeClient.exe

**Expected outcome**: After starting both instances - both console windows should continuously log modifications to  orientation and location attributes, after closing first instance - no events should be logged in the second instance console window.

### Test 4 (takes a lot of time to set up, ignore if you are sure that your changes do no affect Scalability plugin)

**Steps:**

1. Build FIVES on two machines in Debug mode to ensure that `[root]/Binaries/Debug` is created.
2. Delete `[root]/Binaries/Debug/Persistance.dll` on the first machine and `[root]/Binaries/Debug/Motion.dll` on the second
3. Configure two machines as following:
    1. On both machines in the `[root]/Binaries/Debug/scalabilitySyncClient.json` change host to hostname or IP address of the first machine.
    2. On the first mahcine in the `[root]/Binaries/Debug/Scalability.dll.config` set `IsSyncRelay` parameter to `true`.
    3. On the second mahcine in the `[root]/Binaries/Debug/Scalability.dll.config` set `IsSyncRelay` parameter to `false`.
4. Start server on the first machine and wait until it's fully loaded (shows message "The server is up and running...").
5. Start server on the second machine.
6. Start two Web clients on both machines and connect to the localhost server as users "1" and "2" respectively.
7. Try moving around using WASD keys on both clients.

**Expected outcome:** Clients should see each other's movement.

### Test 5 (Keyframe animations)

#### Test 5.1
1. Login to the webclient with Avatar and KeyframeAnimation plugin loaded
2. Move around with Natalie

**Expected Outcome:** Natalie should be playing walking animation while in motion and no animation when stationary

#### Test 5.2
1. Login to the webclient with Avatar and KeyframeAnimation plugin loaded
2. Open the browser console and enter the following code:
    `var avatarEntity  = FIVES.Models.EntityRegistry.getEntity(FIVES.AvatarEntityGuid);`
    `FIVES.Communication.FivesCommunicator.startServersideAnimation(FIVES.AvatarEntityGuid, "walk",`
    `    avatarEntity.xml3dView.xflowAnimations.walk.startKey,
         avatarEntity.xml3dView.xflowAnimations.walk.endKey, -1, 1);`

**Expected Outcome:** Natalie should be playing an infinitely looped walking animation

#### Test 5.3
1. Login to the webclient with Avatar and KeyframeAnimation plugin loaded
2. Open the browser console and enter the following code:
    `var avatarEntity  = FIVES.Models.EntityRegistry.getEntity(FIVES.AvatarEntityGuid);`
    `FIVES.Communication.FivesCommunicator.startServersideAnimation(FIVES.AvatarEntityGuid, "walk",`
    `    avatarEntity.xml3dView.xflowAnimations.walk.startKey,
         avatarEntity.xml3dView.xflowAnimations.walk.endKey, -1, 1);`

3. Enter the following code:

    `FIVES.Communication.FivesCommunicator.startServersideAnimation(FIVES.AvatarEntityGuid, "walk",`
    `    avatarEntity.xml3dView.xflowAnimations.walk.startKey,
         avatarEntity.xml3dView.xflowAnimations.walk.endKey, 1, 4);`

**Expected Outcome:** Natalie should be playing a looped walking animation that is replaced by a walking animation with 4 times the speed after the second line of code. The second walking animation should stop after the first cycle.

#### Test 5.4
_Repeat tests 5.1 - 5.3 using the client method `startClientsideAnimation` instead of `startServersideAnimation` . Outcome should be the same for all 3 tests._

#### Test 5.5
 1. Start two browser client instances
 2. Login with different user names
 3. Walk around with Natalie in one of the clients
 4. Animation should be playing in both clients simultaneously