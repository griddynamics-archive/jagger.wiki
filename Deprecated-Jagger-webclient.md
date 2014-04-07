# Jagger web client

[Actual documentation version](http://griddynamics.github.io/jagger/doc/WebUiMain.html)

To see jagger results you can use jagger webclient.

![Webclient face](http://img-fotki.yandex.ru/get/5625/54759517.0/0_b30a4_40bf714f_XL.png)

Web client is a java web application, which works with a lot of [java web containers](http://en.wikipedia.org/wiki/Web_container).

I will show you how to launch jagger web client with [Apache Tomcat](http://tomcat.apache.org/) 

Download jagger war file from the next link - 

```
https://nexus.griddynamics.net/nexus/content/repositories/public/com/griddynamics/jagger/webclient/1.2.3/webclient-1.2.3.war
```

>! Note: Latest version number you can find in [Release notes](https://github.com/griddynamics/jagger/wiki/Jagger-Release-Notes#jagger-release-notes)

Rename `webclient-X.X.X.war` file to `ROOT.war`

![Rename file to ROOT.war](http://img-fotki.yandex.ru/get/6701/54759517.0/0_b310a_918d236_XL.png)

Open `{Apache Tomcat root folder}/bin/webapps` and remove all files, which have names equal `ROOT`

![Remove Root folder and Root.war(if such exist)](http://img-fotki.yandex.ru/get/6447/54759517.0/0_b30a5_e4f10081_XL.png)


Copy your `Root.war` to the current folder.

![Paste Root.war](http://img-fotki.yandex.ru/get/4126/54759517.0/0_b30c3_1da57555_XL.png)

If your `Tomcat` is not running, execute next command : 

``{Apache Tomcat root folder}/bin/startup.bat`` for Windows or 

``{Apache Tomcat root folder}/bin/startup.sh`` for Unix.


Tomcat will create folder `ROOT`.

Open next file : `/ROOT/WEB-INF/classes/webclient.properties` and set database properties - 

![Database properties](http://img-fotki.yandex.ru/get/5626/54759517.0/0_b30ec_c6738bea_XL.png)
 
 
Shutdown `Apache Tomcat` - 

``{Apache Tomcat root folder}/bin/shutdown.bat`` for Windows or 

``{Apache Tomcat root folder}/bin/shutdown.sh`` for Unix.

And launch **again**.

Now open link `localhost:8080` in your favorite browser.

Web client is ready for use!

![Web UI page](http://img-fotki.yandex.ru/get/6442/54759517.0/0_b310f_a95ece61_XL.png)


Web client has some configuration properties: 

``` properties
# connection to jagger DB 
 jdbc.driver=com.mysql.jdbc.Driver
 jdbc.url=jdbc:mysql://localhost:3306/jaggerdb
 jdbc.user=<username>
 jdbc.password=<password>
```

It is possible to store them in separate file to simplify updating of Web Client. [More ...](https://github.com/griddynamics/jagger/wiki/Jagger-webclient-properties-file-example)

How to configure storage of test results you can read [here ...](https://github.com/griddynamics/jagger/wiki/Jagger-Deployment#external-rdbms-for-storing-test-results)