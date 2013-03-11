What actually going on in plug-in.

The main idea of it is to create deploying script automatically. 

There are 3 main parts in script:
* deploing
* starting Jagger nodes
* collecting results and logs

### Deploying

Deploying goes on each nodes identically, so let us consider **Master** node

Deploying part implies:
* Deleting (if exists) path 'runned_jagger' in user directory. Creating new.

        $ ssh master.name@master.address "rm -rf runned_jagger"
        $ ssh master.name@master.address "mkdir runned_jagger"

* Sending Jagger suite.

        $ scp JAGGER_TEST_SUITE.zip master.name@master.address:runned_jagger

* Unzip Jagger suite.

        $ ssh master.name@master.address "unzip runned_jagger\JAGGER_TEST_SUITE.zip -d runned_jagger" > \dev\null

* Killing previous Jagger process.

        $ ssh master.name@master.address "runned_jagger\stop.sh"
        $ ssh master.name@master.address "runned_jagger\stop_agent.sh"

### Starting Jagger Nodes

Starting goes through start scripts (`start.sh`,`start_agent.sh`) but with specific properties.

##### Starting Master Node

Master starts after starting Kernels and Agents. Plugin waits while Master finished.

    $ ssh master.name@master.address "cd runned_jagger; ./start.sh ./enviroment.properties '
        -Dchassis.conditions.min.agents.count=1 
        -Dchassis.conditions.min.kernels.count=1 
        -Dchassis.storage.rdb.client.driver=com.mysql.jdbc.Driver 
        -Dchassis.storage.rdb.client.url=jdbc:mysql://address:port/name_of_db 
        -Dchassis.storage.rdb.username=user.name 
        -Dchassis.storage.rdb.password=user.password 
        -Dchassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect 
        -Dchassis.roles=MASTER,COORDINATION_SERVER,HTTP_COORDINATION_SERVER 
        -Dchassis.coordinator.zookeeper.endpoint=master.address:2181 
        -Dchassis.storage.fs.default.name=hdfs://master.address/ 
        -Dadditional.property=some.overriden.value 
        -Danother.additional.property=some.concrite.value 
     '"

Let us look deeper, and handle this command line by line.

     ssh master.name@master.address "cd runned_jagger; ./start.sh ./enviroment.properties '

Nothing but starting `start.sh` script with `environment.properties` that was specified by user in plug-in, or default environment properties if last was not specified. If *Ssh Key Path* field defined, then *-i* ssh option take place with specified path. 

     -Dchassis.conditions.min.agents.count=1

Number of **Agent**s specified in plugin.

     -Dchassis.conditions.min.kernels.count=1 

Number of **Kernel**s specified in plugin.

     -Dchassis.roles=MASTER,COORDINATION_SERVER,HTTP_COORDINATION_SERVER 

Services that will start on given node. Here we can see **Master** node. If external data base have not been declared `RDB_SERVER` role adds to `chassis.roles` property.

     -Dchassis.coordinator.zookeeper.endpoint=master.address:2181 
     -Dchassis.storage.fs.default.name=hdfs://master.address/

Point to **Master** node becouse it has **COORDINATION_SERVER** role at same time. It should be noted that by default this property point to Master node with default port. If you want to change it, you should override `chassis.coordinator.zookeeper.endpoint` and `clientPort` properties with *Additional Properties* field in plug-in or edit properties file that pointed in plug-in ([more about properties](https://github.com/griddynamics/jagger/wiki/Configuration-properties)).

     -Dchassis.storage.rdb.client.driver=com.mysql.jdbc.Driver 
     -Dchassis.storage.rdb.client.url=jdbc:mysql://address:port/name_of_db 
     -Dchassis.storage.rdb.username=user.name 
     -Dchassis.storage.rdb.password=user.password 
     -Dchassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect

RDB Properties that comes from *Use External Data Base* field. If this field not specified the same properties but with H2 database will take place.

     -Dadditional.property=some.overriden.value 
     -Danother.additional.property=some.concrite.value 

This is properties from *Aditional Properties* field in plug-in. It comes after any other properties that give you oportunety to override any properties that specifies above.

##### Starting Kernel

Kernel starts and waits for Master node.

     ssh -f -i ssh.key.path.kernel kernel.name@kernel.address "cd runned_jagger; ./start.sh ./enviroment.properties '
	    -Dchassis.roles=KERNEL 
	    -Dchassis.storage.rdb.client.driver=com.mysql.jdbc.Driver 
	    -Dchassis.storage.rdb.client.url=jdbc:mysql://address:port/name_of_db 
	    -Dchassis.storage.rdb.username=user.name 
	    -Dchassis.storage.rdb.password=user.password 
	    -Dchassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect 
	    -Dchassis.coordinator.zookeeper.endpoint=master.address:2181 
	    -Dchassis.storage.fs.default.name=hdfs://master.address/ 
	    -Dadditional.property=some.overriden.value 
	    -Danother.additional.property=some.concrite.value 
    ' > /dev/null 2>&1"

As we can see *Kernel* starts pretty much like *Master*. Except some moments.

     ssh -f -i ssh.key.path.kernel kernel.name@kernel.address "cd runned_jagger; ./start.sh ./enviroment.properties '

`-f` option execute command in daemon mode. So script continue to execute after *Kernel* starts.

	    -Dchassis.roles=KERNEL 

As this node is *Kernel* only KERNEL role specify.

    ' > /dev/null 2>&1"

It means that we do not want to store or see logout anywhere. It is not nessesary. passing logs to jnekins will take place.

##### Starting Agent



### Results