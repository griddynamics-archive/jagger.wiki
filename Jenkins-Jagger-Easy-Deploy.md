# jagger easy deploy

This section describes how to deploy Jagger via `Jagger Easy Deploy` build step.

## Choose 'Jagger Easy Deploy' build step.

![Jagger Easy Deploy build step](https://lh6.googleusercontent.com/-ON61DeeG5Fc/UUMLo0sXi8I/AAAAAAAAABA/Vy4eT-sCss8/s583/JENKINS_PLUGIN_BUILD_STEP_1.png)

After that you can see blank build step view.

## Define Jagger Options

![jagger options](https://lh6.googleusercontent.com/-mDvwtVUzj9w/UUMPbqVsO9I/AAAAAAAAAEA/WKGF8QolzXk/s800/1111.png)

#### Specify Jagger Test Suite 

![jagger test suit](https://lh6.googleusercontent.com/-ffKGVzHX98k/UUMPclRo16I/AAAAAAAAAEc/_hJE5EyylB4/s854/11111_jaggertestsuite.png)

Determine path to zip file of Jagger Test Suite.

#### Specify Environment Properties 

![environment properties](https://lh4.googleusercontent.com/-f2FOCDGj31s/UUMPbjC6XjI/AAAAAAAAAEU/BfmHSRPsDSk/s878/11111_environmentproperties.png)

Determine path to properties file.
Jagger Nodes **MASTER**, **KERNEL**, **COORDINATION_SERVER** will start with that properties file. 

``$./start.sh environment.properties``

Not filled field means that default properties will be used.

``$./start.sh configuration/basic/default.environment.properties``

> **Note!** start point to determine path is {JAGGER_HOME} - "runned_jagger"

##### Additional Environment Properties

![additional properties](https://lh3.googleusercontent.com/-N77gHFPXIKs/UUMPbn-p43I/AAAAAAAAAEY/DKveFbw3Zfs/s873/11111_additionalPropertiesExample.png)

`Additional Environment Properties` can be determined. Some [configuration properties](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html) could be overwritten here.

KEY=VALUE structure 

Each property would be added to start command `start.sh`/`start_agent.sh` via java option `-D` :
 
```
start.sh environment.properties.file 
-Dchassis.master.session.configuration.bean.name=my_configuration
-Dany.other.property=that.will.pass.to.jagger
```

## Data Base Options

![db options false](https://lh3.googleusercontent.com/-LUJzzTlfy5A/UUMRwSTCGZI/AAAAAAAAAE0/Xfxg4OzNrT8/s800/11111_dboptionsfalse.png)

To use external database

* check 'Use External Data Base' mark.

* specify `Rdb Client Url`, `User Name`, `User Password`

![db options true](https://lh6.googleusercontent.com/-cIfX8HUd3wA/UUMRwPWepnI/AAAAAAAAAEw/AB7MsoflAvQ/s800/11111_dboptionstrue.png)

> Actually `Rdb Driver`, `Rdb Dialect` could be changed.

Unchecked mark means that H2 database will be deployed on Master Node.


## Master Node

> Necessarily exist in configuration.

![master blank](https://lh4.googleusercontent.com/-UiGZmDY07IY/UUMT8uZqPBI/AAAAAAAAAFU/lzbdgB8DlI4/s800/11111Master1.png)

Master Node - Jagger Node with **MASTER**, **COORDINATION_SERVER**, **HTTP_COORDINATION_SERVER** permanent roles.

If external data base is not pointed, **RDB_SERVER** role will be added to permanent roles.
If no Kernel specified , **KERNEL** role will be added to permanent roles. 

###### fields:

* `Address` - *required* - address of server where Jagger will deploy.   
* `User Name` - *required* - name of user that uses in ssh connection. 
* `Ssh Key Path` - key path that uses in ssh connection via '-i' option. If this field is not defined ssh command will execute without '-i' option.
* `Java Options` - options of jvm that starts Jagger. (Change default heap size for example).
* `Set JAVA_HOME` - JAVA_HOME can be defined for launching Jagger.

![Master filled](https://lh5.googleusercontent.com/-kLEIxo911IY/UUMT8lKneYI/AAAAAAAAAFY/dzVWK80MDzs/s800/111111_master2.png)

## Kernel

> Optional.

![kernel add](https://lh3.googleusercontent.com/-oUu3uRx2UTQ/UUMWmdd-VdI/AAAAAAAAAGM/12_-MhGkiMs/s800/11111_kernel1.png)

Kernel - Jagger Node with **KERNEL** role

To add KERNEL just click `Add` in 'Kernels' section.

Kernel has the same options as Master.

![kernel blank](https://lh3.googleusercontent.com/-ZBa4-nWjt2s/UUMWmbmu4tI/AAAAAAAAAGU/YiRoim7N5wE/s800/11111_kernel2.png)

To delete current Kernel `Delete` button presented.

## Agent

> Optional.

![agent add](https://lh6.googleusercontent.com/-fPGB7_bzNLM/UUMWdeXZ06I/AAAAAAAAAF4/ZHaafJLAxXk/s800/11111_agentinstallation1.png)

To add AGENT just click `Add` button in 'Agent installation' section.

Agent has the same options as Master pluss additional `Use JMX` option.

![agent blank](https://lh6.googleusercontent.com/-xyuH5HKlX4Q/UUMWdvMMHaI/AAAAAAAAAGA/9Km-lv1ibDY/s800/11111_agent2.png)

* `Use JMX` option enables to monitor jmx services. Define ports splitted with comas that should be monitored on concrete server.

![jmx](https://lh4.googleusercontent.com/-m80eXqZ6qVU/UUMWdjsCd4I/AAAAAAAAAF8/FCYoICYEFtE/s778/111111_jmx.png)
 
To delete current Agent `Delete` button presented.

## Information

Environment properties of jenkins can be used. For example : 

* ![example 1](https://lh4.googleusercontent.com/-dLtodCegKmo/UUMYl4Utb4I/AAAAAAAAAG8/0kN7BPHci28/s707/11111111.png)

* ![example 2](https://lh5.googleusercontent.com/-B_iOXuKmgp8/UUMYmPU52BI/AAAAAAAAAHA/l--hw_mCM54/s720/1111111112.png)

* ![example 2](https://lh5.googleusercontent.com/-fM7k-cem1aU/UUMZT59SkVI/AAAAAAAAAHc/AiogYcoE9XU/s800/11111111113.png)

It could be applied to every field.


-----

To use not default ports for
- H2 database
- Coordination Server port
- Http Server on Master

Do not forget to point appropriate properties in `Additional Properties`.

For instance default http port - 8089. We want to use another 8099. Should be defined
* chassis.coordination.http.port=8099 in `Additional Properties` or in Environment Properties file.
* chassis.coordination.http.url=http://{master-server-address}:8099 in additional properties. 

> More about [configuration properties](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html)

> [How](https://github.com/griddynamics/jagger/wiki/Jenkins-Jagger-Easy-Deploy---how-it-works) easy deploy plug-in actually works