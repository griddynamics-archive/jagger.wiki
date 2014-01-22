# Jagger release notes
## Jagger 1.2.2 Release Notes
5th November 2013

[Release 1.2.2 presentation](https://drive.google.com/file/d/0Bx47TRb7Nm4DS0pzYWVZZTBFTVE/edit?usp=sharing)
![](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4Da0ZFMlEtV2Z2VFE)

### What's new:
+ JFG-377 - Jagger thread count report
+ JFG-402 - Long, Integer, Double custom metrics are supported
+ JFG-405 - Validators affect success rate
+ JFG-408 - Custom metric are shown in Jagger WebUI
+ JFG-415 - Properties are supported in Jagger XML schema
+ JFG-460 - Success rate metric
+ JFG-496 - JBoss serialization is now default for data logging

### Improvements:
+ JFG-359 - Do not remove tests and metrics while select new sessions in WebUI
+ JFG-404 - New aggregators for custom metrics (average, standard deviation)
+ JFG-414 - Improve docu for load: load-user-groups
+ JFG-437 - Change log messages. Describe when test is started, when terminated, why terminated
+ JFG-443 - Move detailed logs about report creating to DEBUG level
+ JFG-444 - Sort labels on "Time Latency Percentile" plot by value (50%, 60%, 70%, ...)
+ JFG-467 - Improve layout of Jagger WebUI summary page
+ JFG-479 - Simplified WebUI launching after version update
+ JFG-482 - Detailed docu about collectors: types (validators / metrics / collectors), flow, examples how to implement
+ JFG-498 - If DB request is not valid => WebUI should report error message on the screen

### Bug fixes:
+ JFG-442 - "load-invocation" invokes only first query in the list, then restarts the list
+ JFG-453 - Latency is calculated for failed by validator transaction
+ JFG-475 - Metrics aggregator can introduce fake points to plot
+ JFG-485 - Endpoint-query pairs list are reinitialized each time new workload thread starts
+ JFG-503 - Wrong Trend plot if metric presents not in every session
+ JFG-526 - If total value in DiagnosticResultEntity table is NULL , WebUI throws exception

# Previous releases
+ [Release 1.2.2](https://github.com/griddynamics/jagger/wiki/Release-1.2.2)
+ [Release 1.2.1](https://github.com/griddynamics/jagger/wiki/Release-1.2.1)
+ [Release 1.2.0](https://github.com/griddynamics/jagger/wiki/Release-1.2.0)
+ [Release 1.1.3](https://github.com/griddynamics/jagger/wiki/Release-1.1.3)