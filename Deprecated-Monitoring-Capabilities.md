# Monitoring Capabilities

Monitoring agent is functionality that allows to

1. gather information about available system resources
   * CPU
   * Memory
   * Network
2. gather information about testing system via JMX
   * Heap memory and non heap memory
   * Minor and major GC runs.

Current implementation uses [Sigar](http://www.hyperic.com/products/sigar) for system resources monitoring and `javax.management.MBeanServerConnection` for information about System Under Test (*SUT*) gathering.

## Monitoring agent life-cycle.

1. Monitoring agent is launched on the same server with *SUT*.  
2. Pinging [cometd](http://cometd.org/) **COORDINATION_SERVER** implementation `chassis.coordination.cometd.url` and registers on **COORDINATION_SERVER** after it's available.
3. Receives Start command from **COORDINATION_SERVER**.
4. Processes received through **COORDINATION_SERVER** commands and sends responses.
5. Receives Stop command from **COORDINATION_SERVER**.
6. goto 2.

## Monitoring configuration
To start **AGENT** run:
```bash
./start_agent.sh -Dchassis.coordination.http.url=http://192.168.56.1:8089 -Djmx.enabled=false 
-Dagent.name=someAgentOnSUT
```
`chassis.coordination.http.url` - URL of Jagger **COORDINATION_SERVER** node

`jmx.enabled` - flag to enable JMX monitoring

`agent.name` - name of agent. Will be displayed in all reports

[all agent properties](http://griddynamics.github.io/jagger/doc/AgentProperties.html)

To make **MASTER** wait for agent(s) set properties in corresponding `environment.properties`
```bash
chassis.conditions.monitoring.enable=true
chassis.conditions.min.agents.count=2
```
Polling interval (how often **KERNEL** sends commands to monitoring agent) could be configured with property `chassis.monitoring.pollinginterval`. Default value (value defined in `default.environment.properties`) is 2000 milliseconds.

[all master properties](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html)

## Sigar configuration.
Sigar library is used by agents to monitor SUT resources utilization (CPU, network, disk io, etc). Sigar doesn't need any configuration. It analyzes whole localhost resources (irrespective how many processes except SUT are launched there).

## JMX monitoring configuration.
JMX connection is used by agent to monitor SUP JVM resources (heap memory, garbage collection, custom parameters).

1.To enable *SUT* monitoring via *JMX* set `jmx.enabled=true` and add opened jmx service (services) to `jmx.services` with *-D* option while launching monitoring agent.
```bash
./start_agent.sh -Dchassis.coordination.http.url=http://192.168.56.1:8089 
    -Djmx.enabled=true -Djmx.services=localhost:9885,localhost:9875 -Dagent.name=someAgentOnSUT
```
`jmx.enabled` - flag to enable JMX monitoring

`jmx.services` - host:port of JMX service

 >> Also you can define name for every service, like:

 >> -Djmx.services=localhost:9885{tomcat},localhost:9875{jetty}

[all agent properties](http://griddynamics.github.io/jagger/doc/AgentProperties.html)

2.To open *JMX* port during *SUT* start add properties to application server start script:
```bash
-Dcom.sun.management.jmxremote
-Dcom.sun.management.jmxremote.port=9870
-Dcom.sun.management.jmxremote.ssl=false
-Dcom.sun.management.jmxremote.authenticate=false
-Djava.rmi.server.hostname=192.168.1.1
```
last property - IP of SUT host

3.Since Jagger 1.2.1 is possible to define custom jmx metrics:

``` xml
<configuration ...>
        <monitoring>
            <monitoring-sut>
                <jmx-metrics>
                    <jmx-metrics-group groupName="OperatingSystemGroup" objectName="java.lang:type=OperatingSystem">
                        <jmx-metric-attribute>MaxFileDescriptorCount</jmx-metric-attribute>
                        <jmx-metric-attribute>OpenFileDescriptorCount</jmx-metric-attribute>
                    </jmx-metrics-group>
                </jmx-metrics>
            </monitoring-sut>
        </monitoring>
    ...
</configuration>
```

> **Note** - value must be a 'Number'. 

With this configuration in the report will be created plot for group 'OperatingSystemGroup' with values of attributes 'MaxFileDescriptorCount' and 'OpenFileDescriptorCount' from MBean object 'java.lang:type=OperatingSystem'  

## JMX monitoring configuration for JBoss 6 and later.

Following section is important if you want to monitor application running with JBoss 6 server or later version. Section is describing feature available starting from **Jagger 1.2.4**

Some day JBoss Application Server decided to introduce it's own JMX. Starting from that time it became tricky to connect to JBoss JMX MBeanServer from normal JConsole. Jagger agents faced same problem. 

Below is example how to monitor application running with JBoss EAP 6.0.0 by Jagger agent. 

1.First your project will require new dependencies in pom.xml file. Dependencies below are for JBoss 6.0. Other JBoss versions will require other versions of libraries. Smile
```
<dependency>
  <groupId>org.jboss.remotingjmx</groupId>
  <artifactId>remoting-jmx</artifactId>
  <version>1.0.3.Final</version>
</dependency>
<dependency>
  <groupId>org.jboss.remoting3</groupId>
  <artifactId>jboss-remoting</artifactId>
  <version>3.2.8.GA</version>
</dependency>
```

2.Second during agent start you will require to set new property to specify JBoss specific JMX service URL
```bash
./start_agent.sh -Dchassis.coordination.http.url=http://192.168.56.1:8089 
    -Djmx.enabled=true -Djmx.url.format=service:jmx:remoting-jmx://%s 
    -Djmx.services=localhost:9885 -Dagent.name=someAgentOnSUT
```
`jmx.url.format` - new property available since Jagger **1.2.4** - JMX service URL format for JBoss

More reading:

[JBoss Using jconsole to connect to JMX on AS7](https://community.jboss.org/wiki/UsingJconsoleToConnectToJMXOnAS7)

[JBoss JMX subsystem configuration](https://docs.jboss.org/author/display/AS71/JMX+subsystem+configuration)

## Add monitoring to tests.
You can monitor `test-group` components. Just add attribute value `monitoringEnabled`=true. Example - 

```
        <test-group id="group2" monitoringEnabled="true">
            <test id="tst3" testDescription="w1">
                <load xsi:type="load-user-groups">
                    <user count="22" startCount="22" life="2h" startIn="0" startBy="0"/>
                </load>
                <termination xsi:type="termination-iterations" iterations="100"/>
            </test>
        </test-group>
```

In your report you will find monitoring graphs.

![monitoring](http://img-fotki.yandex.ru/get/6435/54759517.0/0_afd2d_fc23de4d_XL.png) 


How to configure your report read [here](Generated reports)