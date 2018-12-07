The page describes the data that you will be loading into the Hbase : 
```
{
	"name": "hbaseIndirectInput",
	"connectionType": "REMOTE",
	"tableName": " name ",  
	"hbaseSiteConfig": {
		"hbase.zookeeper.quorum": "<IP>",                    //Zookeeper host server IP 
		"hbase.zookeeper.property.clientPort": "<Port>",     //Zookeeper host server Port 
		"hbase.rootdir": "<file:///path>"                   // a temp file path for hbase data dir
	},
	"rows": [{
		"rowKey": "<key>",
		"data": {
			"<Col Family name>": {                   //column family name
				"Key": "<value>"                 // "qualifierKey":"qualifierValue"
			}
		}
	}]
}
```

* Zookeeper host server IP must also be added in etc/host file
