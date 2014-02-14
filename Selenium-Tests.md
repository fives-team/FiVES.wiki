Selenium is a browser driver framework, which we use for automating UI tests with the client.

# Installation

To use Selenium one needs to download and install the Chromedriver 2.9 from http://chromedriver.storage.googleapis.com/index.html?path=2.9/. Please downooad the archive corresponding for the operating system you install Selenium on and unpack it somewhere convenient, e.g. `C:\Selenium\ChromeDriver\chromedriver.exe` or `~/chromedriver/chromedriver`. Then add the folder containing the unpacked binary to the PATH variable.

On **Windows 7**. Open Computer -> Properties -> Advanced System Settings (in the list on the left) -> Advanced (tab) -> Environment Variables... (button in the bottom). There find the PATH in the list or create one if it's missing. Add the full path to the containing directory to the end of the list. Use ";" as a separator for directories in the PATH.

On **Ubuntu**. First rename the binary "chromedriver" into "chromedriver.exe", because otherwise Selenium doesn't find it. Then add the following line to the `~/.bash_profile`: `export PATH=$PATH:/dir/where/chromedriver/is/`. Reboot your computer.

# Usage

Tests are created withing NUnit framework, but you can you Selenium assemblies to drive the browser. If you try to use SendKeys` and `Click` and they fail - try using JavaScript (see snippet below).

A few useful code snippets:

**Starting/stopping FIVES server for the whole TextFixture**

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

**Starting and stopping Chrome driver**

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

Note that `try-finally` is required to make sure that no Chrome instances are left over if the test fails. Alternatively you can use:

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

Note that if you use `return` keyword in the script, the returned value is returned to C#.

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

The snippet above ensures that avatar actually moves at least a bit before releasing the key.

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
var jsExecutor = driver as IJavaScriptExecutor;
jsExecutor.ExecuteScript(
    "$('#signin-login').val(arguments[0]);" + 
    "$('#signin-password').val(arguments[1]);" +
    "$('#signin-btn').click();", username, password);
```

Note that it's possible to pass arguments from C#, which are available via `arguments` array in JavaScript.

# Documentation

[Tutorials](http://docs.seleniumhq.org/docs/03_webdriver.jsp)

[Advanced Usage](http://docs.seleniumhq.org/docs/04_webdriver_advanced.jsp)

[Class Reference](http://selenium.googlecode.com/svn/trunk/docs/api/dotnet/index.html)