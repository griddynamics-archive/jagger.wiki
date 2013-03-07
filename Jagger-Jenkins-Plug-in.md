# jagger-jenkins-plugin

This section describes jagger-jenkins-plugin.

Plugin gives ability to add two build steps to jenkins job:
* Jagger Easy Deploy
* Jagger Session Comparison

### Jagger Easy Deploy

Deploy Jagger via ssh to specified servers. Allows to deploy Jagger without scripting (Execute shell build step). Plug-in create script automatically.

Starting of Jagger goes via 'start.sh' / 'start_agent.sh' scripts.

more details

requirements for jagger-servers:
* linux
* ssh server
* java

### Jagger Session Comparison
