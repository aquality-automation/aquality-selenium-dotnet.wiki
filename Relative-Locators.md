Selenium 4 introduces Relative Locators. These locators are helpful when it is not easy to construct a locator for the desired element, but easy to describe spatially where the element is in relation to an element that does have an easily constructed locator. You can get more details about them [here](https://www.selenium.dev/documentation/webdriver/elements/locators/#relative-locators). 
To simplify the work with relative locators, aquality.selenium.locators package has been added to the aquality-selenium framework. The main functionality is implemented in the RelativeBy wrapper of this package. The following examples demonstrate the functionality of this class.

## Tested application
Tests can be found in the test.integration.LocatorTests class. All tests work with [this ](https://www.selenium.dev/documentation/webdriver/elements/locators/#relative-locators)page. A fragment of the page is presented below (searched elements are in red frames).
![image](https://user-images.githubusercontent.com/110230000/225877701-c3d61029-bf26-43ba-bce4-565f042bd4e7.png)

