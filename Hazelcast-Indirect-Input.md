This page is intended to provide guidance on building indirect input for Hazelcast in embedded mode as well as client mode.

**** Server mode ****
When using hazelcast indirect input in server mode , it will create a hazelcast instance and set its discovery via zookeeper which will be spawned in local, so in order to enable any service to use this hazelcast, the service yaml should point to local zookeeper for hazelcast data store.  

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
* Group identifies the group name of hazelcast instances.
* User identifies the user name to access a given group or cluster of hazelcast instances.
* Password should be the password for the above user
* Maps contains the map of the MapName to the data required to load data into that map, in above case "testMap" depicts the hazelcast map name , map data depicts data to be loaded into testMap, KeyClass identifies class name of key where as value identifies class name of value.
* SerializerConfig: If you are using POJO's as Values in your hazelcast Map, then you should provide the mapping of that POJO class to class name which will be used to serialise/deserilise while fetching or loading data via hazelcast. Example -> For a map like IMap<String, OEV>, for OEV class we have a serialiser class name as OEVSerialiser in class path, then serialiser config will have 
"serializerConfigMap": { "fully qualified class name of OEV": "fully qualified class name of OEVSerialiser"}







