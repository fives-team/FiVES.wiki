Selenium is a browser driver framework, which we use for automating [[Manual Tests]].

# Installation

## Chrome Driver

To use Selenium one needs to download and install the Chromedriver 2.9 from http://chromedriver.storage.googleapis.com/index.html?path=2.9/. Please download the archive corresponding to the operating system you want to run Selenium on and unpack it somewhere convenient, e.g. `C:\Selenium\ChromeDriver\chromedriver.exe` or `~/chromedriver/chromedriver`. Then depending on the OS do the following:

On **Windows 7**. Right-click Computer in Start Menu, select Properties, click on Advanced System Settings in the list on the left, switch to Advanced tab, click on Environment Variables button in the bottom. There find the PATH variable in the top (user) list or create one if it's missing. Edit it and add the full path of the directory with `chromedriver.exe` to the end of the list. Use ";" to separate new entry from the previous ones if any. Click OK and OK. Restart Visual Studio.

On **Ubuntu**. First rename the binary `chromedriver` into `chromedriver.exe`, because otherwise Selenium doesn't find it. Then add the following line to the `~/.bash_profile`: `export PATH=$PATH:/path/to/chromedriver`, where `/path/to/chromedriver` should be replaced with full path to directory containing `chromedriver.exe`. Reboot.

## Web Server

Selenium tests expect a Web Server running on the `localhost` mapping path on the server `projects/test-client` to `[FIVES]/WebClient` directory, where `[FIVES]` is a root directory of the project. We do not provide instructions on setting up a local server, but refer to documentation of the server of your choice. For example, you may use [XAMPP](https://www.apachefriends.org/index.html) on Windows or [apache2](http://packages.ubuntu.com/search?keywords=apache2) on Linux.

After installing, please test your setup. Opening [http://localhost/projects/test-client/client.xhtml](http://localhost/projects/test-client/client.xhtml) in a browser should display a test application.

# Usage

Tests are created with NUnit framework, but you can you Selenium API to drive the browser.

A few useful code snippets:

**Starting/stopping FIVES server before/after all tests**

```cs
[TestFixtureSetUp]
public void StartServer()
{
    ProcessStartInfo serverInfo = new ProcessStartInfo("FIVES.exe");
    serverInfo.WindowStyle = ProcessWindowStyle.Hidden;
    server = Process.Start(serverInfo);
}

[TestFixtureTearDown]
public void StopServer()
{
    server.Kill();
}
```

**Starting and stopping Chrome driver (opens a new window)**

```cs
IWebDriver driver = new ChromeDriver();
try
{
    // Test...
}
finally
{
    driver.Quit();
}
```

Note that `try-finally` is required to make sure that no Chrome instances are properly closed even if the test fails. Alternatively you can use:

```cs
[SetUp]
public void StartChrome()
{
    driver = new ChromeDriver();
}

[TearDown]
public void QuitChrome()
{
    driver.Quit();
}
```

**Opening a page**

```cs
driver.Navigate().GoToUrl("http://localhost/projects/test-client/client.xhtml");
```

**Logging in**

```cs
Tools.Login(driver, "username", "password");
```

**Executing some JavaScript**

```cs
var jsExecutor = driver as IJavaScriptExecutor;
string avatarGuid = (string)jsExecutor.ExecuteScript("return FIVES.AvatarEntityGuid");
```

Note that if you use `return` keyword in the script, the returned value is returned to C#. You can also pass values from C# to JavaScript, which become available via `arguments` array:

```cs
jsExecutor.ExecuteScript("alert(arguments[0] + ':' + arguments[1])", "foobar", 42);
```

This will show a popup with text "foobar:42".

**Waiting until an element with a given ID appears in the DOM**

```cs
// Test will fail if waiting takes more than this timeout.
TimeSpan timeout = TimeSpan.FromSeconds(10);

WebDriverWait wait = new WebDriverWait(driver, timeout);
IWebElement avatarTransformElement = wait.Until(
    driver => driver.FindElement(By.Id("transform-" + avatarGuid)));
```

**Getting attribute value, waiting until it changes**

```cs
var currentTranslation = avatarTransformElement.GetAttribute("translation");
wait.Until(d => avatarTransformElement.GetAttribute("translation") != currentTranslation);
```

**Pressing/releasing some keys**

```cs
IHasInputDevices input1 = driver1 as IHasInputDevices;
var currentTranslation = avatarTransformElement.GetAttribute("translation");
input1.Keyboard.PressKey("w");
wait.Until(d => avatarTransformElement.GetAttribute("translation") != currentTranslation);
input1.Keyboard.ReleaseKey("w");
```

This snippet ensures that avatar actually moves at least a bit before releasing the key.

**Entering text and clicking with Selenium API**

```cs
IWebElement someInput = driver.FindElement(By.Id("someInputId"));
someInput.SendKeys("username");

IWebElement someButton = driver.FindElement(By.Name("someButtonName"));
someButton.Click();
```

This seems to fail with elements positioned absolutely. Please see next snippet.

**Entering text and clicking with JavaScript**

```cs
jsExecutor.ExecuteScript(
    "$('#signin-login').val(arguments[0]);" + 
    "$('#signin-password').val(arguments[1]);" +
    "$('#signin-btn').click();", username, password);
```

# Documentation

[Tutorial](http://docs.seleniumhq.org/docs/03_webdriver.jsp)

[Advanced Usage](http://docs.seleniumhq.org/docs/04_webdriver_advanced.jsp)

[Class Reference](http://selenium.googlecode.com/svn/trunk/docs/api/dotnet/index.html)