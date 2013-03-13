### Jagger has archetype which contains some examples how you can add new possibilities. 
For get it you must create new projeject from arhetype with command:
```bash
mvn archetype:generate 
 -DarchetypeGroupId=com.griddynamics.jagger 
 -DarchetypeArtifactId=jagger-suite-archetype-examples 
 -DarchetypeVersion=`${VERSION}`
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

***
After create project from archetype you will see structure like this:
* `java`
    * `calculator`
        * **ResponseSize.java** - contains custom calculator
    * `distributor`
        * **RandomQueryDistributor.java** - contains custom distributor
    * `groovy`
        * **GroovyInvokerDelegate.java** - contains delegate for groovy invoker
        * **GroovyScenarioSupplier.java** - contains suppler for groovy scenario
    * `invoker`
        * **PageVisitorInvoker.java** - contains custom invoker
    * `provider`
        * **FileReaderIterable** - contains custom provider
    * `validator`
        * **ResponseFromFileValidator** - contains custom validator

Also there is some resource-files
* `resources`
    * `profiles`
        * `basic`
            * **environment.properties** - properties for run **Jagger**
    * `suite`
        * `distributor`
            * **distributor.conf.xml** - contains bean with **RandomQueryDistributor**
        * `groovy`
            * `sources`
                * **GroovyExampleScenarioFactory.groovy** - source code of **ScenarioFactory** on groovy  
                * **GroovyPageVisitorInvoker.groovy** - source code of **Invoker** on groovy
            * **groovyscenario.conf.xml** - contains bean with **GroovyScenarioSupplier**
        * `invokers`
            * **groovyinvoker.conf.xml** - contains bean with **GroovyInvokerDelegate**
            * **invokers.conf.xml** - contains bean with **PageVisitorInvoker**
        * `provider`
            * `resources`
                * **endpoints.txt** - contains list of endpoints for **FileReaderIterable**
                * **queries.txt** - contains list of queries for **FileReaderIterable**
            * **fileprovider.conf.xml** - contains beans with **FileReaderIterable**
        * `validator`
            * `resources`
                * **response.txt** - contains response for **ResponseFromFileValidator**
        * **collectors.conf.xml** - contains beans with **ValidationCollectorProvider**, **ResponseSize**
        * **defaults.config.xml** - contains default collectors
        * **test.suite.conf.xml** - contains configuration
        * **test.suite.scenario.conf.xml** - contains scenarios for configuration

***

**ResponseSize**, **PageVisitorInvoker**  - That classes from the first archetype (Getting started)

Now more about added things in this archetype.

**RandomQueryDistributor** - this distributor randomly, with uniform distribution, gets an endpoint and a query from the provider.

**GroovyInvokerDelegate** - this is delegate for groovy invoker. That takes groovy source, compiles it to class, then delegates method-calls to him.

**GroovyScenarioSupplier** - this is a supplier for scenario factory, which creates scenario from groovy code

**FileReaderIterable** - this is an example of provider, which reads strings from file

**ResponseFromFileValidator** - this is an example of validator, which reads file, and comparing if with  result of request