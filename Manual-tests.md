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
7. Select "Actions / Move Entities" in client "2"
8. Select "Actions / Spin Entities" in client "1"
9. Open the web-page in a third window
10. Login with username "3"

_Additional steps with **Persistence** Plugin loaded_:

11. Close browser instances of user 1 and 2
12. Stop and restart the server
13. Open a new browser window and log in as user 4

**Expected outcome:** All Entities should perform synchronized motion in all 3 clients.

_With **Persistence** Plugin loaded_: The scene state displayed in Client 4 should be the same as still visible in Client 3 from before the server restart

### Test 3

**Steps:**

1. Start the server
2. Open the build directory for the NativeClient project (<root>/NativeClient/bin/<platform>/)
3. Edit the NativeClient.exe.config: set EnableRotation and EnableMovement to true
4. Start the NativeClient.exe
5. Edit the NativeClient.exe.config: set EnableRotation and EnableMovement to false
6. Start the NativeClient.exe
7. Close first instance of the NativeClient.exe

**Expected outcome**: After starting both instances - both console windows should continuously log modifications to  orientation and location attributes, after closing first instance - no events should be logged in the second instance console window.