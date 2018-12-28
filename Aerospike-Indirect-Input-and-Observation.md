# Aerospike Indirect Input and Observation
	{
		"indirectInputs": [{
			"name": "aerospikeIndirectInput",
			"data": {
				"namespace": "namespace name", // eg : dsp-santa
				"host": "host IP", // stage IP on which aerospike is running 
				"port": port number, // port on whcih aerospike is running
				"set": "set name", // eg : olm
				"records": [{
					"key1": {  // primary key will be user id or listing id
						"bin1": "String1",
						"bin2": "String2"
					}
				}, {
					"key2": { // another user id or listing id
						"bin1": "String3",
						"bin2": "String4"
					}
				}]
			}
		}],
		"observations": [{
			"name": "httpObservation"
		}]
	}