https://github.fkinternal.com/Flipkart/component-blackbox-testing/blob/master/src/test/resources/redis-example.json

The above file contains a sample of how you can load the data into Redis. Currently it has support for hashmap and plain key value data structures. In case of need of additional data structure, raise an issue.

* Redis process will be started locally taking the port 6379 and 26379 for sentinel.
* Make sure application config of service is also pointing to the same host and port.
* In the above file redis observation contains data as well while it's not really necessary. The below dsl is sufficient to convey "Give all the hashmaps and keyValues that are present in the redis". It will be populated in the observation by the framework so that test writer can write assertions on top of it.

```
"observations": [
    {
      "name": "redisObservation",
      "clusterType": "SENTINEL",
      "masterName" : "master",
      "hashMaps": [],
      "keyValues" : {}
    }
  ]
```

