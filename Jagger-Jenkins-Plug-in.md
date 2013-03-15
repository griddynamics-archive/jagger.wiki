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

[**HOW TO**](https://github.com/griddynamics/jagger/wiki/Jenkins-Jagger-Easy-Deploy) deploy Jagger via Jagger Easy Deploy build step.

[**How it works**](https://github.com/griddynamics/jagger/wiki/Jenkins-Jagger-Easy-Deploy---how-it-works) actually.

### Jagger Session Comparison

Check session status. 

Check comparison decision.

##### How to get plug-in
 ...