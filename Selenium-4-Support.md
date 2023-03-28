One of the main innovations of Selenium 4 is support for the Chrome DevTools Protocol (CDP), which allows to simulate the work of the browser Developer Tools (for example, slowing down the Internet connection, getting logs from the browser console, etc.). These tools can greatly simplify test development and allow you to test previously inaccessible or hard-to-reach functionality of a web application. In Aqality Selenium, Selenium 4 DevTools functionality is implemented in the following classes: [DevToolsHandling](https://github.com/aquality-automation/aquality-selenium-java/blob/master/src/main/java/aquality/selenium/browser/devtools/DevToolsHandling.java), [EmulationHandling](https://github.com/aquality-automation/aquality-selenium-java/blob/master/src/main/java/aquality/selenium/browser/devtools/EmulationHandling.java), [JavaScriptHandling](https://github.com/aquality-automation/aquality-selenium-java/blob/master/src/main/java/aquality/selenium/browser/devtools/JavaScriptHandling.java), [NetworkHandling](https://github.com/aquality-automation/aquality-selenium-java/blob/master/src/main/java/aquality/selenium/browser/devtools/NetworkHandling.java).

### [CDP Emulation Domain]()
### [CDP Network Domain]()
### [DevTools handling]()
### [JS handling]()
### [User agent override]()
### [Relative locators]()