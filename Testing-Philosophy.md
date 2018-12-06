The scope of this library is to achieve blackboxtesting for microservices.

The following concept in image is borrowed from xunit patterns to have a structured way of writing tests to microservices.
![](http://xunitpatterns.com/Interaction%20Points.gif)

* Direct Input => API to test
* Indirect Input => any dependencies for the api to work and for the test writer to have control over tests. Some examples include response from a dependent http server, data in mysql etc.
* Observation => HttpResponse, write to a data store.


* If the data in mysql table is <d1> and the response from dependent http api is <re1> then api <api1> should be responding with status code 200 and the response body should be <re2>

In the above example
d1,re1 are indirect inputs
api1 is direct input.
observation is httpObservation with 2 assertions.
