#Custom endpoint and query providers

### Implemented providers:
* [[File provider]]
* [[CSV provider]]

### To add your custom endpoint or query providers you need to do:

1. **Create class which implements interface Iterable**

```java
package test;
...
public class CustomProvider implements Iterable<String> {
    @Override
    public Iterator<String> iterator() {
        ...
    }
}
```
2. **Create bean in XML file in one of the subdirectories directory "suite" with this class**
```xml
    <beans:bean id="customProvider" class="test.CustomProvider"/>
```
3. **Create component "endpoint-provider" with type "endpoint-provider-ref"  or "query-provider"  with type "query-provider-ref". Then set attribute "ref" to id of provider bean**
```xml
    <scenario ...>
        ...
        <endpoint-provider xsi:type="endpoint-provider-ref" ref="customProvider"/>
        <query-provider xsi:type="query-provider-ref" ref="customProvider"/>
    </scenario>
```