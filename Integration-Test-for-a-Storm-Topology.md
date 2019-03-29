This document walks through step by step process in creating an Integration test for a topology.
Here am taking through an example of a PnP topology called SMI SchedulingTopology.

* PreRequisties
  * Add dependency on component-testing library
```
<dependency>
    <artifactId>component-testing</artifactId>
    <groupId>com.flipkart</groupId>
    <version>2.4</version>
</dependency>
```
  * Create a config file that corresponds to the topology and replace all external endpoints. A minimal sample is given below for example. This will make sure you are essentially testing the topology in **isolation**. It's a good practice to place the modified file in test resources directory.
```
name: "smi-scheduling-topology"
kafka_spout_config:
  name: "kafka-spout"
  bootstrap_servers: "localhost:9092" # replaced in memory kafka


redis_cluster_config:
   cluster_connect_config:
   host_ports: "localhost:6379" # replaced in memory redis

dm_config:
   listing_signal_fetch_url: "http://localhost:7777/v1/listings/signals/bulk/limited/" # replaced with a mock server on port 7777

service_client_config:  #replaced with a mock server 7777
  host: "localhost" . 
  port: 7777
```

  * Create a class under test directory called SchedulingTopology that implements TestableTopology



