## Terms
**Master** - Jagger unit responsible for real time coordination of Kernels, data processing. Master can host Coordination service and master DB with final results. Besides this master host catalog of the distributed data storage

**Kernal** - Jagger unit responsible for workload generation, data storage, agents polling

**Agent** - optional Jagger unit deployed on boxes with System Under Test to monitor system under test hardware and JVM state

> **Note** - Use the same version of JVM for all nodes 

## Operation modes
### Local mode

Master and Kernel(s) are running in one JVM
![Top level structure](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DblA4bFVOeXNYNkE)

### Local mode with started agent(s)

Master and Kernel(s) are running in one JVM. Agent is started separately on System Under Test site
![Top level structure](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DTHlHYUE4V3NySzQ)

### Distributed mode with agent(s)

Master coordinates a farm of Kernels that generate workload and collect telemetry from Agents. Agents are optionally deployed on boxes with System Under Test
![Top level structure](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DWjEzRk5MZzZMSkE)