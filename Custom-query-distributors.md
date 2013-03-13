#Custom query distributors

### To add your custom query distributors you need to do:

1. **Create class which extends class QueryPoolLoadBalancer**

```java
package test;
...
public class CustomDistributor<Q, E>  extends QueryPoolLoadBalancer<Q, E> {
   @Override
    public Iterator<Pair<Q, E>> provide() {
        ...
    }
}
```
2. **Create bean in XML file in one of the subdirectories directory "suite" with this class**
```xml
    <beans:bean id="customDistributor" class="test.CustomDistributor"/>
```
3. **Create component "query-distributor" with type "query-distributor-ref" and set attribute "ref" to id of bean**
```xml
    <scenario ...>
        ...
        <query-distributor xsi:type="query-distributor-ref" ref="customDistributor"/>
    </scenario>
```