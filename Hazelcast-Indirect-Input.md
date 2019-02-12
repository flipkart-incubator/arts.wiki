This page is intended to provide guidance on building indirect input for Hazelcast in embedded mode as well as client mode

Hazelcast indirectInput for client server mode.
````
    {
      "name": "serverhzIndirectInput",
      "group": "test",
      "password": "test",
      "user": "test",
      "hazelcastDS": {
        "maps": {
          "testMap": {
            "mapData": {
              "testKey": "testValue"
            },
            "keyClass": "java.lang.String",
            "valueClass": "java.lang.String"
          }
        }
      },
      "serializerConfigMap": {}
    }

````








