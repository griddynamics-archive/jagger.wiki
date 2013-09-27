This is an example of launching Web Client with stand alone properties file using [Apache Tomcat](http://tomcat.apache.org/).
We recommend to use stand alone property file to store setup of DB connection. It will simplify updating of Web Client to new versions.

>! Note that this ability appeared **since version 1.2.1**

#### 1. Download Jagger WebClient war file

Download latest version.

```
https://nexus.griddynamics.net/nexus/content/repositories/public/com/griddynamics/jagger/webclient/1.2.2-m6/webclient-1.2.2-m6.war
```

#### 2. Create jagger webclient properties file

![Creating properties file](https://lh4.googleusercontent.com/-ngmn3uGEpOc/UkVrDLCKbzI/AAAAAAAAAKo/q1TaUVYNVyM/s793/createNewFile.png)

Add webclient properties: 

![adding properties](https://lh3.googleusercontent.com/-35HxxOJRSck/UkVrDJahRvI/AAAAAAAAAKk/HI2rFH7Sd-Q/s564/addProperties.png)


#### 3. Add jagger.webclient.properties to catalina.properties

![Adding Jagger webclient property to Catalina](https://lh6.googleusercontent.com/-bmUBo7DqK6g/UkWOF1yR0LI/AAAAAAAAALA/eCRk3e1TlPU/s825/addCatalinaproperty.png)

#### 4. Restart Tomcat to let resolution of new property

```
cd ${tomcat-home}
./bin/shutdown.sh
./startup.sh
```

#### 5. Deploy Jagger webclient 

Simply rename Jagger webclient war file to *ROOT.war*. 
And add it to `${tomcat-home}/webapps`.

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
   


