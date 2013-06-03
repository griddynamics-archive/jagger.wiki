#### This provider reads comma-separated values of object
You can use this component via next steps:

1. **Create class which implements interface "ObjectCreator":**
 ```java
 package test;

 import com.griddynamics.jagger.providers.creators.ObjectCreator;

 public class RequestCvsWrapper implements ObjectCreator<RequestPath> {

    private String[] header;

    @Override
    public RequestPath createObject(String... strings) {
        RequestPath ret = new RequestPath();
        if(header!=null){
            for (int i = 0; i < header.length; i++){
                if ( header[i].equals("host") ) {
                    ret.setHost(strings[i]);
                } else if( header[i].equals("path") ){
                    ret.setPath(strings[i]);
                }
            }
        } else {
            ret.setHost(strings[0]);
            ret.setPath(strings[1]);
        }
        return ret;
    }

    @Override
    public void setHeader(String[] header) {
        this.header = header;
    }
 }
 ```
There is 2 implemented methods: 
 * `public RequestPath createObject(String... strings)` - creating object from array of strings.
 * `public void setHeader(String[] header)`   - setting header of CSV-file for usage in `createObject`. If you not use headers - you can leave it empty


2. **Create bean with this class**
 ```xml
    <beans:bean id="query-creator" class="test.RequestCvsWrapper"/>
 ```

3. **Create component `query-provider` with type `endpoint-provider-csv`. And create sub-component `object-creator` with type `object-creator-ref` and set attribute `ref` to creator bean name. If you uses header - set attribute `readHeader` to `true` in `query-provider` component**
 > This component requires attribute path. 

 > Also you can set one of three parsing strategies: `DEFAULT`, `EXCEL` and `TDF`

 ```xml
    <query-provider id="queryProvider" xsi:type="query-provider-csv" 
        path="queries.csv" readHeader="true"  strategy="EXCEL">
        <object-creator xsi:type="object-creator-ref" ref="endpoints-creator" />
    </query-provider> 
 ```

