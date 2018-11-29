# Usability

1. Create a separate module in your service adding the dependency on component-testing and adding dependency on service jar.
    ```
    <artifactId>component-testing</artifactId>
    <groupId>com.flipkart</groupId>
    <version>1.0-SNAPSHOT</version>
    ```
2. Write an Implementation for ServiceStarter which implements SUT. You need to implement 2 methods 
    1. start() : where you need to start your service.
    2. getUrl() : return the url for service under test. For eg : http://localhost:port
3. Decide the API to test. Identify the Inputs and Observations for your API.

