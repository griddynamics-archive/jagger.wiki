[Actual documentation version](http://griddynamics.github.io/jagger/doc/WebUiMain.html)


This is an example of launching Web Client with stand alone properties file using [Apache Tomcat](http://tomcat.apache.org/).
We recommend to use stand alone property file to store setup of DB connection. It will simplify updating of Web Client to new versions.

>! Note that this ability appeared **since version 1.2.1**

We assume you have already downloaded and started Jagger Web Client like described in [[Jagger webclient]]

#### 1. Create jagger webclient properties file

![Creating properties file](https://lh4.googleusercontent.com/-ngmn3uGEpOc/UkVrDLCKbzI/AAAAAAAAAKo/q1TaUVYNVyM/s793/createNewFile.png)

Insert DB connection properties to this file: 
```
  jdbc.driver=com.mysql.jdbc.Driver
  jdbc.url=jdbc:mysql://localhost:3306/jaggerdb
  jdbc.user=jagger
  jdbc.password=rocks
```


#### 2. Add jagger.webclient.properties to catalina.properties

```
jagger.webclient.properties=${catalina.home}/conf/jagger.properties
```
![Adding Jagger webclient property to Catalina](https://lh6.googleusercontent.com/-bmUBo7DqK6g/UkWOF1yR0LI/AAAAAAAAALA/eCRk3e1TlPU/s825/addCatalinaproperty.png)

#### 3. Restart Tomcat to let resolution of new property

```
cd ${tomcat-home}
./bin/shutdown.sh
./startup.sh
```

__________________

> ! Note that if webclient can not resolve standalone properties file, default properties will be used: 
> ```
  plot.data.compressing.threshold=0.03
  plot.data.compressing.minCountForProcessing=100
  plot.rendering.taskBoundariesEnabled=true
  jdbc.driver=com.mysql.jdbc.Driver
  jdbc.url=jdbc:mysql://localhost:3306/jaggerdb
  jdbc.user=jagger
  jdbc.password=rocks
  ```

[[Jagger webclient]]
   

