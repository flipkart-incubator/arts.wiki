* Changes in builder
  * add method wrapSpout in your topologySpecific builder and use that to set your spout.
```
protected BaseRichSpout wrapSpout(BaseRichSpout baseRichSpout){
        return baseRichSpout;
}

topologyBuilder.setSpout(name, wrapSpout(kafkaSpout),parallelism);
```

* Create an IntegrationTest class for your Topology
```
package flipkart.pnp.smi.scheduling.topology.integration.tests;

import com.flipkart.component.testing.orchestrators.StormTestOrchestrator;
import flipkart.pnp.smi.scheduling.topology.SchedulingTopologyBuilder;
import flipkart.pnp.smi.scheduling.topology.config.SmiSchedulingTopologyConfig;
import org.apache.storm.topology.base.BaseRichSpout;
import org.junit.BeforeClass;

public class SchedulingTopologyIT {

    /**
     * builder to wrap the original spouts.
     */
    class WrappedSpoutBuilder extends SchedulingTopologyBuilder {

        private final StormTestOrchestrator stormTestOrchestrator;
        private int tuplesToBeEmitted;

        WrappedSpoutBuilder(StormTestOrchestrator stormTestOrchestrator, int tuplesToBeEmitted) {
            this.stormTestOrchestrator = stormTestOrchestrator;
            this.tuplesToBeEmitted = tuplesToBeEmitted;
        }

        @Override
        protected BaseRichSpout wrapSpout(BaseRichSpout baseRichSpout) {
            return stormTestOrchestrator.wrapSpout(baseRichSpout, tuplesToBeEmitted);
        }
    }

    @BeforeClass
    public void setUpToplogy() {
        PnPTestableTopology<SmiSchedulingTopologyConfig, SchedulingTopologyBuilder> pnPTestableTopology = new PnPTestableTopology<>("scheduling-topology-config.yml", SmiSchedulingTopologyConfig.class);
        StormTestOrchestrator stormTestOrchestrator = new StormTestOrchestrator(pnPTestableTopology);
        pnPTestableTopology.setBuilder(new WrappedSpoutBuilder(stormTestOrchestrator, 1));
    }
}

```


