The [DevToolsHandling](https://github.com/aquality-automation/aquality-selenium-dotnet/blob/master/Aquality.Selenium/src/Aquality.Selenium/Browsers/DevToolsHandling.cs) class contains a set of general methods for handling the Chrome DevTools Protocol (CDP).

## Performance metrics
Selenium 4 implements methods to collect performance metrics based on CDP [Performance](https://chromedevtools.github.io/devtools-protocol/tot/Performance/) methods (e.g. Nodes - number of DOM nodes on a page, ScriptDuration - total execution of all JS scripts). The following wrapper methods were created in Aquality Selenium to collect performance metrics:

