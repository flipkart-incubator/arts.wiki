# Usability

1. Create a separate module in your service adding the dependency on component-testing and a dependency on service jar.
    ```
    <artifactId>component-testing</artifactId>
    <groupId>com.flipkart</groupId>
    <version>1.1-SNAPSHOT</version>
    ```
2. Define the [Test Specification](https://github.fkinternal.com/Flipkart/component-blackbox-testing/wiki/Defining-Test-Specification)
3. Write a Test using the specification runner if you are using a dropwizard service.
```
new SpecificationRunner(String specFilePath, String serviceConfigPath, String serviceUrl, Class<?> serviceMainClass).run() 
```
4. The above line will return observations requested. Which you can write asserts on top of them.

