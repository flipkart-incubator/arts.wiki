The page describes the data that you will be loading into elastic search.
``` 
   {
     "name": "elasticSearchIndirectInput",
     "connectionInfo": {
       "clusterName": "name", // name of the cluster
       "host": "host IP",    // localhost or stageIP
       "connectionType": "REMOTE"
     },
     "documentsOfIndexAndType": [
       {
         "suffixOfindex": "1",  // prefixes with regression_<suffixOfindex>
         "type": "listing",
         "routingKey": "seller_id", // optional
         "mappingFile": "src/main/resources/listing_index_mapping.json", 
         "documents": [
           {
    	         //document structure
           
           } ]
       }
     ]
    }
```
* "**documentOfIndexAndType**" contains list of an index and type with different data indexed using different document key.
* The term "**suffixOfindex**" takes the value given for it and creates the index named "regression_<suffixOfIndex>".
* The key "mappingFile" refers to the file having mapping parameters and is used while indexing the document. Here the relative path of the file is given.
   