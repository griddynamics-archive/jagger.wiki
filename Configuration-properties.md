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

