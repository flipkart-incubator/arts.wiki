* Changes in builder
  * add method wrapSpout in your topologySpecific builder and use that to set your spout.
```
protected BaseRichSpout wrapSpout(BaseRichSpout baseRichSpout){
        return baseRichSpout;
}

topologyBuilder.setSpout(name, wrapSpout(kafkaSpout),parallelism);
```

