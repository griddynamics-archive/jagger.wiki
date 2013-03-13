#Configuration files

## Configuration file

Jagger configuration file is a file, which has an extension `.conf.xml`. It looks like this - 
```
<?xml version="1.0" encoding="UTF-8"?>

<beans:beans
        xmlns="http://www.griddynamics.com/schema/jagger"
        xmlns:beans="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.griddynamics.com/schema/jagger
        http://www.griddynamics.com/schema/jagger.xsd
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd"
        >

        .....

</beans:beans>
```
Configuration file can contains jagger components and [spring beans](http://static.springsource.org/spring/docs/1.2.9/reference/beans.html), for example - 
```
<beans:beans
        xmlns="http://www.griddynamics.com/schema/jagger"
        xmlns:beans="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.griddynamics.com/schema/jagger
        http://www.griddynamics.com/schema/jagger.xsd
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd"
        >

        <endpoint-provider xsi:type="endpoint-provider-list">
                <endpoint>http://google.com</endpoint>
                <endpoint>http://google.ru</endpoint>
        </endpoint-provider>

        <beans:bean id="responseSize" class="com.griddynamics.jagger.calculator.ResponseSize"/>

</beans:beans>
```

## Configuration components

###Components type

Some configuration components have more than one type. For example -  such components as `configuration`, `test-suite`, `test`, `report` have only **one type**. To use this components you need only to create an element with a name of component - 

```
        <report outputReportLocation="test-report.pdf">
            <session-comparators baselineId="777" strategy="worstCase"/>
        </report>
```

But a lot of components have multiple type choice. Component `load` has next types - `load-tps`, `load-threads`, `load-user-group`, `load-user-groups`, `load-invocation`. To use one of type add attribute `xsi:type` to your element - 

```
       <load xsi:type="load-tps" value="100" maxThreadNumber="1000"/>
```

In this example, element load have a type - `load-tps`, you can configure attributes `value` and `maxThreadNumber`.

###Configuration
The main jagger configuration component is `configuration`. It say jagger what to do. You can configure [jagger tests](Test suite) and [report](Reporting) with this element. To choose certain configuration - set `id` of configuration in [propertie file](Configuration properties). Example of `configuration` - 
```
    <configuration id="exampleConfiguration">
        <test-suite id="JaggerTestSuit">
               <test-group id="myFirstSearchTest">
                   <test id="jaggerPage" testDescription="jaggerPageTest">
                       <load xsi:type="load-tps" value="100" maxThreadNumber="1000"/>
                       <termination xsi:type="termination-iterations" iterations="1000" maxDuration="2h"/>
                   </test>

                   <test id="googlePage" testDescription="googlePageTest">
                       <load xsi:type="load-threads" count="1"/>
                       <termination xsi:type="termination-background" />
                   </test>
               </test-group>
        </test-suite>
        
        <report outputReportLocation="test-report.pdf"/>
    </configuration>
```

###Import
You can use configuration components from another files. To use it - you need to import this files.

For example - you have a file called **queryproviders.conf.xml** with component `query-provider`
```
<beans:beans
        xmlns="http://www.griddynamics.com/schema/jagger"
        xmlns:beans="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.griddynamics.com/schema/jagger
        http://www.griddynamics.com/schema/jagger.xsd
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd"
        >

       <query-provider id="qp1" xsi:type="query-provider-list">
              <query>index.html</query>
              <query>screenshots.html</query>
              <query>download.html</query>
       </query-provider>        

</beans:beans>
```

And we have another file, where we want to use this component. We need to import file **queryproviders.conf.xml**. Add next construction - `<beans:import resource="file-name.config.xml"/>`.

Example -   

```
<beans:beans
        xmlns="http://www.griddynamics.com/schema/jagger"
        xmlns:beans="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.griddynamics.com/schema/jagger
        http://www.griddynamics.com/schema/jagger.xsd
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd"
        >

       <beans:import resource="queryproviders.conf.xml"/>

       <scenario id="pageScenario" xsi:type="scenario-query-pool">
           <query-distributor xsi:type="query-distributor-round-robin"/>
           <query-provider xsi:type="query-provider-ref" ref="qp1"/>
       </scenario>     

</beans:beans>
```
 