# Custom invoker

### To add your custom invoker you need to do:

1. **Create class which implements interface "Invoker"**

```java
package test;
...
public class CustomInvoker implements Invoker<String, String, String> {
    @Override
    public String invoke(String path, String endpoint) throws InvocationException {
        ...
    }
}
```
2. **Create bean in XML file in the directory "suite/invokers/" with this class**
```xml
    <beans:bean id="customInvoker" class="test.CustomInvoker"/>
```
3. **Create component "invoker" with type "invoker-class" and set attribute "class" with full class name of invoker**
```xml
    <scenario ...>
        ...
        <invoker xsi:type="invoker-class" class="test.CustomInvoker"/>
    </scenario>
```