* There is also support to use **@SearchAll** just like **@FindAll**

`@SearchAll(value = {`
            
`@SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "allTextboxes"),`

`@SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "something1")})`

`private List<WebElement> allTextboxes;`
    
* There is also support to use **@SearchBys** just like **@FindBys**
    
`@SearchBys(value = {`
            
`@SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "allTextboxes"),`
            
`@SearchBy(locatorsFile = PageObjectsConfig.LANDING_PAGE, nameOfTheLocator = "something1")})`

`private List<WebElement> allTextboxesBys;`



**Next : **[Different-Locator-Types](https://github.com/hemanthsridhar/custom-page-factory/wiki/Different-Types-available-to-add-in-JSON)