The page describes the data that you will be loading into elastic search.
``` 
   {
     "name": "elasticSearchIndirectInput",
     "connectionInfo": {
       "clusterName": "name", // name of the cluster
       "host": "host IP",    // stageIP
       "connectionType": "REMOTE"
     },
     "documentsOfIndexAndType": [
       {
         "suffixOfindex": " suffix ",  // prefixes with regression_<suffixOfindex>
         "type": " type name",
         "routingKey": " key ", // optional
         "mappingFile": "file.json", //relative path 
         "documents": [
           {
                "_id" : <id of your document> // this is mandatory otherwise issue while loading
    	         //document structure
           
           } ]
       }
     ]
    }
```
* "**documentsOfIndexAndType**" contains list of an index and type with different data indexed using different document key.
* The term "**suffixOfindex**" takes the value given for it and creates the index named "regression_<suffixOfIndex>".
* The key "**mappingFile**" refers to the file having mapping parameters and is used while indexing the document. Here the relative path of the file is given.

* If "**connectionInfo**" is not provided then a local embedded Elastic search cluster would be spawned with following values
```
        "clusterName": "elasticsearch", 
        "host": "127.0.0.1",   
        "connectionType": "IN_MEMORY"
```
    
   