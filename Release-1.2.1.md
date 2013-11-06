## Jagger 1.2.1 Release Notes
19th Jule 2013

### What's new:

+ load that provides fixed request rate (rps) to SUT
+ automatic Warm up for tps and rps load
+ custom jmx metrics support. Now you can configure your application specific metrics to be collected.
+ custom metric graphs are now shown in jagger Web client
+ open file descriptiors metric is added

### Bug fixes:

+ FIX: Major GCs are not reported correctly
+ FIX: JFG-391 improve labels on chart pop-up window 
+ FIX: JFG-394 impossible to add long comment
+ FIX: JFG-392 Charts are not aligned by time
+ FIX: OOM while aggregating metrics 
+ FIX: Wrong parameter description in com.griddynamics.jagger.agent.model.DefaultMonitoringParameters
+ FIX: JFG-286 Monitoring Session Comparison issue 
+ FIX: JFG-407 External DB configuration is not overriden by command-line arguments 
+ FIX: JFG-401 display test duration in HRF 
+ FIX: JFG-398 Jagger Jenkins plugin is unusable on Jenkins slave 
