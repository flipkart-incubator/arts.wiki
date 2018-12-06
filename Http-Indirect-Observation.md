If httpIndirectObservation is defined in the test specification
then the result of specRunner.run() includes httpIndirectObservation.

The response is nothing but the list of [serveEvents](https://github.com/tomakehurst/wiremock/blob/master/src/main/java/com/github/tomakehurst/wiremock/stubbing/ServeEvent.java) of wiremock

This can be used for assertions like

* request to /path/a should be made 
* httpMethod should be PUT 
* header should have h1
* body contains abc