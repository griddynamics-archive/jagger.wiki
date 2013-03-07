# jagger-jenkins-plugin

Plugin gives ability to add two build steps to jenkins job:
* Jagger Easy Deploy
* Jagger Session Comparison

### Jagger Easy Deploy

Deploy Jagger via ssh to specified servers. Allows to deploy Jagger without scripting (Execute shell build step). Plug-in create script automatically.

Starting of Jagger goes via 'start.sh' / 'start_agent.sh' scripts.

requirements for jagger-servers:
* linux
* ssh server
* java

[more details](https://github.com/griddynamics/jagger/wiki/Jenkins-Jagger-Easy-Deploy)

### Jagger Session Comparison

Check session status. 

Check comparison decision.

Looks into `result.xml` file.

##### How to get plug-in
 ...