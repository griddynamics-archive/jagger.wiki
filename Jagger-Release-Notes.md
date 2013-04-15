## Jagger version 1.1.3
19th March 2013

### What’s New:
+ New Custom Spring Schema for Jagger tests configuration https://github.com/griddynamics/jagger/wiki#user-documentation
+ Jagger Jenkins plug-in https://github.com/griddynamics/jagger/wiki/Jagger-Jenkins-Plug-in
+ Maven archetype for Jagger Test Suite project. Test Suite Examples.
+ JBoss serialization option to enable Jagger Distributed mode for not-serializable request/responce services testing 
+ 'Attendant' option for workload task so it is terminated then all main tasks are finished

### Defects fixed:
+ FIX: Jagger requires too match DB connections.
+ FIX: Jagger may skip tests in case of long response from agent
+ FIX: Test is excluded from report and session is green if some task failed to execute
+ FIX: Wrong Success Rate calculation
+ FIX: TimeoutException during results collection from long test
+ FIX: Superfluous Service Traffic
+ FIX: Distributed Jagger tests may fail in the middle of execution 