In order to use the custom page factory,

We need to use the below code

```java
PageFactory.initElements(new SearchWithFieldDecorator(new FileBasedElementLocatorFactory(driver)), this);
```