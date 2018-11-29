This page describes on how you can mock an external dependency over http.
In the Test Data definition. Under list of indirect Inputs, you need to add the below structure.

```
{
      "name": "httpIndirectInput",
      "specification": {
        "request": {
          "method": "GET/POST", //get or post
          "url": "/dependent/path"
        },
        "response": {
          "status": 200,
          "body": <responsebody> // responsebody which you are expecting from dependent system
        }
      }
    },
```
Once you define this and when you run. A mock server will be launched on PORT 7777. So make sure your config file was pointing to the same : For eg: if your config file contains a dependency with config http://10.34.56.34 (elb of your dependent service). change to http://localhost:7777

what this ensures is whenever your application makes a request with the path "/dependent/path" it will respond with the response you have defined under "body".

This way you can make your tests repeatable and deterministic.