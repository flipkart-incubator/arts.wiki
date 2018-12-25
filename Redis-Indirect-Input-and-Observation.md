https://github.fkinternal.com/Flipkart/component-blackbox-testing/blob/master/src/test/resources/redis-example.json

The above file contains a sample of how you can load the data into Redis. Currently it has support for hashmap,set and plain key value data structures to load into different dbs. In case of need of additional data structure, raise an issue.

* Redis process will be started locally taking the port 6379 and 26379 for sentinel.
* Make sure application config of service is also pointing to the same host and port.
* Currently inmemory local server of redis doesn't have the capability of password. So you may have to make some changes in your code by making jedis connection config driven in terms of password

```
{
  "indirectInputs": [
    {
      "name": "redisIndirectInput",
      "clusterType": "SENTINEL", <SENTINEL/SINGLE_HOST>
      "masterName": "master",
      "dbToDSMap": {
        "7": {
          "hashMap": {
            "outerKey1": {
              "innerKey1": "innerValue1",
              "innerKey2": "innerValue2"
            },
            "outerKey2": {
              "innerKey1": "innerValue1",
              "innerKey2": "innerValue2"
            }
          },
          "keyValues": {
            "k1": "v1",
            "k2": "v2"
          }
        },
        "8": {
          "hashMap": {
            "outerKey1": {
              "innerKey1": "innerValue1",
              "innerKey2": "innerValue2"
            },
            "outerKey2": {
              "innerKey1": "innerValue1",
              "innerKey2": "innerValue2"
            }
          },
          "keyValues": {
            "k1": "v1",
            "k2": "v2"
          },
          "set" : {
            "setKey" : ["v1", "v2"]
          }

        }
      }
    }
  ],
  "observations": [
    {
      "name": "redisObservation",
      "clusterType": "SENTINEL",
      "masterName": "master",
      "dbIndices": [ <retrive all data structures from below indices>
        7,
        8
      ]
    }
  ]
}
```

