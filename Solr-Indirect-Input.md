The page describes the data to be loaded into the solr
```
{
      "name":"solrIndirectInput",
      "connectionType":" type of connection", 
      "solrData":
        {
          "coreName":"core name",
          "solrConfigFiles":"relative path",
          "uniqueKey":"unique key",
          "documents":[
            //list of documents to be indexed
          ]
        }
    }
```

* **connectionType** : can be IN_MEMORY or REMOTE
* **solrConfigFiles**: relative path of the folder containing **solrconfig.xml, solr.xml and managed-schema**
* **uniqueKey**   : unique key to retrieve each document under the core