# Jagger release notes
[Our compatibility policy](Compatibility policy)

## Jagger 1.2.4 Release Notes
7th April 2014

[Release 1.2.4 presentation](https://drive.google.com/file/d/0Bx47TRb7Nm4DRmYwQi1vSGdXcUU/edit?usp=sharing)
![](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4Da0ZFMlEtV2Z2VFE)

### What's new:
 + JFG-518 - Display not matched tests in Web UI
 + JFG-575 - Display information about jagger nodes environment (OS, CPU core number, Java version, etc)
 + JFG-577 - Possibility to mark sessions invalid in WebUI
 + JFG-579 - Filter sessions by tags in WebUI
 + JFG-632 - JMX connection for JBoss 6
 + JFG-634 - Support metrics for test groups
 + JFG-658 - Add CPU wait time to CPU utilization plot

### Improvements:
 + JFG-383 - user comment for each session from Web UI
 + JFG-470 - Improve documentation of Jagger properties file
 + JFG-578 - Invocation listener with JaggerServices(MetricService, SessionInfoService) support
 + JFG-582 - Test data aggregation and writing to DB takes too much time
 + JFG-584 - When opened by hyperlink session tree shows first sessions instead of selected sessions
 + JFG-598 - Do not use explicit Maven repositories in POM
 + JFG-600 - Move aggregated value to the center of time interval where it was aggregated for all plots
 + JFG-604 - Create test case for Jagger WebUI performance
 + JFG-605 - Save all monitored parameters as metrics
 + JFG-672 - Improve fetching of monitoring plot data

### Bug fixes:
 + JFG-542 - Strange behavior Jagger if nodes monitored by JMX have long GC
 + JFG-545 - Infinite Sleep Loop During Report Creation
 + JFG-602 - WebUI is loading tree view very long time - several minutes
 + JFG-609 - Improvement of Web Ui performance
 + JFG-647 - ${report.session.comment} must be a default session comment value( in SessionMetaDataStorage)
 + JFG-666 - report size increased dramatically with changing version from 1.2.2 to 1.2.4-m4


# Previous releases
+ [Release 1.2.3](https://github.com/griddynamics/jagger/wiki/Release-1.2.3)
+ [Release 1.2.2](https://github.com/griddynamics/jagger/wiki/Release-1.2.2)
+ [Release 1.2.1](https://github.com/griddynamics/jagger/wiki/Release-1.2.1)
+ [Release 1.2.0](https://github.com/griddynamics/jagger/wiki/Release-1.2.0)
+ [Release 1.1.3](https://github.com/griddynamics/jagger/wiki/Release-1.1.3)