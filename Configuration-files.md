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
            <endpoint-provider xsi:type="endpoint-provider-list">
                <endpoint>http://google.com</endpoint>
                <endpoint>http://google.ru</endpoint>
            </endpoint-provider>

            <beans:bean id="responseSize" class="com.griddynamics.jagger.calculator.ResponseSize"/>
```

## Configuration components


