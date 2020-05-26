**Microsoft Edge versions 18 and 19 requirements** to start and use browser via selenium webdriver:
***

1. Go to Settings > Update and Security > For Developer and then select “Developer mode”.

For Microsoft Edge builds prior to 18, install a previous release of WebDriver:

1. Download webdriver from [Microsoft Edge Legacy](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/)
2. You need to override [Browser](https://github.com/aquality-automation/aquality-selenium-dotnet/blob/master/Aquality.Selenium/src/Aquality.Selenium/Browsers/BrowserFactory.cs) property in BrowserFactory and create browser like it is done below: 

```csharp
var browserProfile = AqualityServices.Get<IBrowserProfile>();
var commandTimeout = AqualityServices.Get<ITimeoutConfiguration>().Command;
var driverSettings = browserProfile.DriverSettings;
RemoteWebDriver driver = new EdgeDriver("{path to folder, where you download MicrosoftWebDriver.exe}",
                        (EdgeOptions)driverSettings.DriverOptions, commandTimeout);
new Browser(driver);
```