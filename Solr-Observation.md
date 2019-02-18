The page describes the data to be retrieved out of solr after indexing it.
```
{
      "name":"solrObservation",
      "connectionType":"type of connection",
      "solrExpectedData":
        {
          "coreName":" core name",
          "queryFile":"relative path",
          "documents":[
            //expected document list
          ]
        }
    }
```
* **connectionType** : can be IN_MEMORY or REMOTE
* **queryFile**  : relative path to the file having query details