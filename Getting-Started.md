#Getting Started

##Creating a jagger test-suite project with **Maven**

Go to the folder, where you would like to save your jagger test-suite project, and run next command -

`
mvn archetype:generate -DarchetypeGroupId=com.griddynamics.jagger -DarchetypeArtifactId=jagger-suite-archetype 

-DarchetypeVersion=1.1.3-rc2 -DarchetypeRepository=https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/]
`

Maven will ask you to enter `groupId`, `artifactId`, `version` and `package` name. The result if this operation must be a folder with `artifactId` name.

> **!Note** - Use a name of artifact, that not equals **jagger-suite-archetype**. Use a name of package, that start with letter, and contains only letters, numbers and character '_'. 

###Example
...example how to create test-suite project 

## Run jagger test-suite 

### 1 Step - Build test-suite 

Now you need to build your test-suite project. Go to generated folder and run a command

`mvn clean install`

### 2 Step - Launch test-suite
If your build was succesful, go to the folder - `/target/{artifactdId}-{version}-full/` and execute next command

`./start.sh profiles/basic/environment.properties`

Where `start.sh` is a launch script and `profiles/basic/environment.properties` is a [[configuration properties]] how to launch jagger.

### 3 Step - Jagger results
All results jagger write to [database](https://github.com/griddynamics/jagger/wiki/Jagger-Databases) and to [report](https://github.com/griddynamics/jagger/wiki/Reporting), which you can find in current folder. 
