### Jagger has archetype which contains some examples how you can add new possibilities. 
For get it you must create new projeject from arhetype with command:
```bash
mvn archetype:generate 
 -DarchetypeGroupId=com.griddynamics.jagger 
 -DarchetypeArtifactId=jagger-suite-archetype-examples 
 -DarchetypeVersion=1.1.3-rc3 
 -DarchetypeRepository=https://nexus.griddynamics.net/nexus/content/repositories/jagger-releases/
```

Then input groupId, artifactId, version, and root package for generated project. After that you can load this project in IDE, and enjoy the simplicity of the **Jagger**.

***
Archetype contains some tests with custom elements. Let's see on this one by one.

Here is list:
* Calculator
* Distributor
* Invoker
* Provider
* Validator
* Groovy

***
### Calculator
To use your custom calculator in the test you need to do:
* Create class which implementing **MetricCalculator** interface
* Create bean with this class
* Create element "metric" with type "metric-custom" and set attribute "calculator" with id of bean
* Add this element in the "info-collectors", which is in the "test-description"-element

### Distributor
To use your custom distributor in the test you need to do:
* Create class which extends class **QueryPoolLoadBalancer**
* Create bean with this class
* Create element "query-distributor" with type "query-distributor-ref" and set attribute "ref" to id of bean
* Add this element in the "scenario"-element

###Invoker
To use your custom invoker in the test you need to do: 
* Create class which implements interface **Invoker**
* Create bean in XML file in the directory "suite/invokers/" with this class
* Create element "invoker" with type "invoker-class" and set attribute "class" with full class name of invoker

