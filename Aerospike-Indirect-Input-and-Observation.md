The page defines indirect input and observation for aerospike.
```{
      "name": "aerospikeIndirectInput or aerospikeObservation",
      "connectionInfo":{
        "host": "HostIP",
        "port": port
      },
      "aerospikeData": [
        {
          "namespace": "namespaceName",
          "set": "setName",
          "records": [
            {
              "PK": "key1",
              "binData": {
                "binkey": "value"
              }
            },
            {
              "PK": "key2",
              "binData": {
                "binKey": "value"
              }
            }
          ]
        }
      ]
    }
```