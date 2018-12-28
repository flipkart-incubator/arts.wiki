# Aerospike Indirect Input and Observation
    {
     "indirectInputs": [
       {
        "name": "aerospikeIndirectInput",
	"data": {
	  "namespace": "dsp-santa",
	  "host": "172.28.128.4",
	  "port": 3000,
	  "set": "olm",
	  "records": [
            {
	      "key1": {
	        "bin1": "String1",
	        "bin2": "String2"
              }
	    },
            {
	      "key2": {
	        "bin1": "String3",
	        "bin2": "String4"
	      }
	    }
          ]
	}
      }
    ],
     "observations": [
       {
	 "name": "httpObservation"
       }
      ]
     }
