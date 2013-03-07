# Configuration properties

---

*chassis.roles* - Comma-separated list of roles. When Jagger starts the corresponding services are launched. 
~~~
#chassis.roles=MASTER
#chassis.roles=RDB_SERVER
#chassis.roles=COORDINATION_SERVER
#chassis.roles=MASTER,COORDINATION_SERVER,RDB_SERVER
#chassis.roles=KERNEL
chassis.roles=MASTER,KERNEL,COORDINATION_SERVER,RDB_SERVER,HTTP_COORDINATION_SERVER
~~~

---

*chassis.master.session.configuration.bean.name* - Name of session configuration bean that will be executed by master. Should be specified for not default value.
~~~
#chassis.master.session.configuration.bean.name=testConfiguration
chassis.master.session.configuration.bean.name=httpTestTargetConfiguration
~~~

---

*chassis.coordination.bean* - is bean name that implements Coordinator interface.
~~~
# memoryCoordinator (local mode only), zookeeperCoordinator
#chassis.coordination.bean=zookeeperCoordinator
chassis.coordination.bean=memoryCoordinator
~~~

---

*chassis.coordinator.zookeeper.endpoint* should be determined in distributed mode on each Jagger Node. 
It present address and port of Zookeeper Server (on Jagger Node with COORDINATION_SERVER role). 2181 - default port
~~~
# Address and port of ZooKeeper Server
# Should be detemined on each Node in distributed mode . 2181 default port
#chassis.coordinator.zookeeper.endpoint=172.56.45.222:2181
~~~

---

*chassis.log.storage.bean* is bean name that implements FileStorage interface.
default were implemented localFileStorage (local mode only), hdfsStorage
~~~
#chassis.log.storage.bean=hdfsStorage
chassis.log.storage.bean=localFileStorage
~~~

---

*chassis.storage.fs.default.name* should be defined on each Jagger Node if hdfsStorage uses. Present address of Jagger Node with MASTER role.
~~~
#chassis.storage.fs.default.name=hdfs://172.56.45.222/ 
~~~

---

##### Parameters of JDBC 

H2 and MySQL are currently supported - default is H2

Size of batch to store.
~~~
chassis.storage.hibernate.batch_size=50
~~~

Following properties should be added to each Node in distributed mode
~~~
#chassis.storage.rdb.client.driver=org.h2.Driver
#chassis.storage.rdb.client.url=jdbc:h2:tcp://localhost:8043/jaggerdb/db 
# 8043 - default port for H2
#chassis.storage.rdb.username=jagger
#chassis.storage.rdb.password=rocks
#chassis.storage.hibernate.dialect=org.hibernate.dialect.H2Dialect

chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
chassis.storage.rdb.client.url=jdbc:mysql://{mysql.server}:3306/jaggerdb
chassis.storage.rdb.username=*****
chassis.storage.rdb.password=*****
chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
~~~

---

*chassis.conditions.monitoring.enable* - switch for manage agent count control , aggregeting information from monitoring. *true* value means , that Coordination Server awaits agents in count of *chassis.conditions.min.agents.count* property value
~~~
#chassis.conditions.monitoring.enable=true
#chassis.conditions.min.agents.count=2
chassis.conditions.monitoring.enable=false
~~~

Kernel count control 
~~~
chassis.conditions.min.kernels.count=1
~~~

---

*chassis.master.reporting.report.format* - format of report (PDF, HTML) .

*chassis.master.reporting.report.file.name* - report file name .

~~~
chassis.master.reporting.report.format=PDF
chassis.master.reporting.report.file.name=report.pdf
~~~

---

*chassis.engine.e1.reporting.session.comparison.baseline.session.id* - baseline session ID for session comparison. If this value is set to '#IDENTITY' then session will be compared with itself (for testing purposes)
~~~
chassis.engine.e1.reporting.session.comparison.baseline.session.id=#IDENTITY
#chassis.engine.e1.reporting.session.comparison.baseline.session.id=115
~~~
