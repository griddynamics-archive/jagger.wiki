This is an example of launching Web Client with standalone properties file using [Apache Tomcat](http://tomcat.apache.org/).

>! Note that this ability appeared **since version 1.2.1**

##### 1. Download Jagger WebClient war file

```
https://nexus.griddynamics.net/nexus/content/repositories/public/com/griddynamics/jagger/webclient/1.2.2-m6/webclient-1.2.2-m6.war
```

##### 2. Create jagger webclient properties file

![Creating properties file](https://lh4.googleusercontent.com/-ngmn3uGEpOc/UkVrDLCKbzI/AAAAAAAAAKo/q1TaUVYNVyM/s793/createNewFile.png)

##### 3. Add jagger.webclient.properties to catalina.properties

![adding properties](https://lh3.googleusercontent.com/-35HxxOJRSck/UkVrDJahRvI/AAAAAAAAAKk/HI2rFH7Sd-Q/s564/addProperties.png)

##### 4. Restart Tomcat to let resolution of new property

```
cd ${tomcat-home}
./bin/shutdown.sh
./startup.sh
```

##### 5. Deploy Jagger webclient 

Simply rename Jagger webclient war file to *ROOT.war*. 
And add it to `${tomcat-home}/webapps`.

That is it. 


