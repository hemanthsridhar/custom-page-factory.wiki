# Problem statement : 
One of the problems with the page factory from selenium support package is that we can't read the locators 
from an external source like a property file or a json.
This project provides us wrappers on top of page factory to read locators from JSON files.

If we have a JSON for example

[
  {
    "name": "forgottenPasswordLinkInAlert",
    "type": "xpath",
    "value": "//div[@role='alert']/descendant::a"
  }
]

name : name of the locator
type : type of the locator
value : value of the locator

In the Page Objects class 

@SearchBy(locatorsFile = PageObjectsConfig.ERROR_MSG_PAGE, nameOfTheLocator = "forgottenPasswordLinkInAlert")
private WebElement forgottenPasswordLinkInAlert;

The locatorsFile value must be the path to the json
The nameOfTheLocator value must be the same as the one provided in the json. In this case it is forgottenPasswordLinkInAlert

There is also support to use @SearchAll just like @FindAll

@SearchAll(value = {
            @SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "allTextboxes"),
            @SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "something1")})
private List<WebElement> allTextboxes;
    
There is also support to use @SearchBys just like @FindBys
    
@SearchBys(value = {
            @SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "allTextboxes"),
            @SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "something1")})
private List<WebElement> allTextboxesBys;

type can be the following below
type provided in json is case-sensitive
id
css
className
xpath
linkText
partialLinkText
name
tagName
accessibilityId
uiautomator
IosUIautomation
iosClassChain
androidViewTag
iOSNsPredicateString
image
windowsAutomation
custom