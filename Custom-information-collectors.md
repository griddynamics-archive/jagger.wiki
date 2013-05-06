There is two types of collectors: validator and metric.

### To create custom metric:

1. **Create class which implementing interface "MetricCalculator"**
```java
package test;
...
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

> !Note - don't forget to set `id` of metric. It will be displayed in report.

```xml
    <test-description ...>
        <info-collectors ...">
            <metric id="customMetric1" xsi:type="metric-custom" calculator="customMetric"/>
        </info-collectors>
    </test-description>
```
> If you want print plot in report by this metric in time - just set attribute "plotData" to "true":

```xml
   <metric id="customMetric1" xsi:type="metric-custom" calculator="customMetric" plotData="true"/>
```

***
### To create custom validator:
1. **Create class which extends class "ResponseValidator"**
```java
package test;
...
public class CustomValidator<Q, E, R> extends ResponseValidator<Q, E, R> {

    @Override
    public String getName() {
        ...
    }

    @Override
    public boolean validate(Q query, E endpoint, R result, long duration) {
        ...
    }
}
```
2. **Create component "validator" with type "validator-custom" and set attribute "validator" with full class name of validator**
```xml
<test-description ...>
    <info-collectors ...>
         <validator xsi:type="validator-custom" validator="test.CustomValidator"/>
    </info-collectors>
</test-description>
```



