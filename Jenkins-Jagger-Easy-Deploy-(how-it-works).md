What actually going on in plug-in.

The main idea of it is to create deploying script automatically. 

There are 3 main parts in script:
* deploing
* starting Jagger nodes
* collecting results and logs

### Deploying

Deploying part implies:
* Deleting (if exists) path 'runned_jagger' in user directory. Creating new.

>      $ ssh master.name@master.address "rm -rf runned_jagger"
     $ ssh master.name@master.address "mkdir runned_jagger"

* Sending Jagger suite.

>      $ scp JAGGER_TEST_SUITE.zip master.name@master.address:runned_jagger

* Unzip Jagger suite.

>      $ ssh master.name@master.address "unzip runned_jagger\JAGGER_TEST_SUITE.zip -d runned_jagger" > \dev\null

* Killing previous Jagger process.

>      $ ssh master.name@master.address "runned_jagger\stop.sh"
     $ ssh master.name@master.address "runned_jagger\stop_agent.sh"

### Starting Jagger Nodes

### Results