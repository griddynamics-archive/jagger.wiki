There is two types of collectors: validator and metric.

To create custom metric:

1. **Create class which implementing interface "MetricCalculator"**
```java
package test;

public class CustomMetric implements MetricCalculator<String> {
    @Override
    public Integer calculate(String response) {
        ...
    }
}

```
2. **Create bean with this class**
```xml
<bean id="customMetric" class="test.CustomMetric"/>
```
3. **Create component "metric" with type "metric-custom" and set attribute "calculator" with id of the bean**
```xml
    <test-description ...>
        <info-collectors ...">
            <metric xsi:type="metric-custom" calculator="customMetric"/>
        </info-collectors>
    </test-description>
```