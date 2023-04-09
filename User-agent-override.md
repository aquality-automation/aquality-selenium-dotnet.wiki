Chrome DevTools Protocol provides two methods for overriding the browser user agent: [Network.setUserAgentOverride](https://chromedevtools.github.io/devtools-protocol/tot/Network/#method-setUserAgentOverride) and [Emulation.setUserAgentOverride](https://chromedevtools.github.io/devtools-protocol/tot/Emulation/#method-setUserAgentOverride). The difference between them is not much, often either of these methods can be used. But if, for example, you need to explicitly override the accept-language header of the request, then Emulation.setUserAgentOverride should be used. In Aquality Selenium the work with Network.setUserAgentOverride is implemented in NetworkHandling class, with Emulation.setUserAgentOverride - in EmulationHandling class. 

The user agent override is demonstrated in the OverrideUserAgenTest class. All tests in a given class set the same user agent and language (where possible), as shown below.
![image](https://user-images.githubusercontent.com/110230000/225875734-5b4c52dc-8ae0-4233-b644-8b4485a81ec4.png)

##  EmulationHandling
The EmulationHandling class provides the following methods to override the user agent:

void setUserAgentOverride(String userAgent, Optional<String> acceptLanguage, Optional<String> platform) - overrides user agent, language and platform (e.g. Win32, Linux x86_64, etc.);
void setUserAgentOverride(String userAgent) - overrides browser user agent;
void setUserAgentOverride(Map<String, Object> params) - overrides the user agent via parameters that are directly used in the DevTools command for the Emulation.setUserAgentOverride method..
The overrideUserAgentViaNetworkTest, overrideUserAgentByParametersMapTest, and overrideUserAgentAndLanguageTest tests demonstrate how these methods work.
![image](https://user-images.githubusercontent.com/110230000/225875802-badd5f91-fe5b-4618-acda-944851696700.png)
![image](https://user-images.githubusercontent.com/110230000/225875814-d2328620-40b4-4908-914a-d70b348a2e5e.png)
![image](https://user-images.githubusercontent.com/110230000/225875830-7327221a-b4b4-4b30-86f4-c271515a95b4.png)

##  NetworkHandling
The NetworkHandling class provides the following methods to override the user agent:

void setUserAgent(String userAgent) - sets the user agent for the browser;
void setUserAgent(Network.UserAgent userAgent) - uses the Network.UserAgent class to set the user agent.
![image](https://user-images.githubusercontent.com/110230000/225875887-acfda78f-9790-481a-9978-0fe3b7e0628e.png)

##  DevToolsHandling
Here is demonstrated overriding the user agent by explicitly calling CDP commands using methods of the DevToolsHandling class.
![image](https://user-images.githubusercontent.com/110230000/225875942-13e96f10-c328-4e28-8b6c-649181d5cea5.png)
In the overrideUserAgentByVersionSpecificCommandTest, the user agent is overridden by passing the result of Emulation.setUserAgentOverride() method to sendCommand() method. In this test, in addition to the user agent, the browser language is also overridden.
![image](https://user-images.githubusercontent.com/110230000/225875971-456d9bbb-2729-4840-bd9c-8d3092bf8f8a.png)
In the overrideUserAgentByCdpCommandTest the user agent is overridden by the executeCdpCommand() method (Emulation.setUserAgentOverride command).
