* Once the document is indexed into elastic search , the "**ElasticSearchLocalConsumer**" file retrieves the data indexed with the help of details given under documents to fetch.
* The key "**queryFile**" refers to the file having elastic search query to make a search. The relative path of the file is given in the value.

      "observations": [
          {
            "name": "elasticSearchObservation",
            "connectionInfo": {
              "clusterName": "name", // name of the cluster
              "host": " IP ",      // StageIP
              "connectionType": "REMOTE"
            },
            "documentsToFetch": [
              {
                "suffixOfindex": " suffix ",  // prefixes with regression_<suffixOfindex>
                "typeName": " type name",
                "routingKey": " key ", // optional
                "queryFile": " query.json "  //relative path
              }
            ]
          }
        ]