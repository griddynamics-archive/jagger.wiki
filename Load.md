# Load

`load` is a jagger component that describes how often targets will be under load.

This component has a multiple type choice. Possible types - 

* `load-tps`
This type of load imitates an exact number of transactions per second. Where transaction is invoke from Jagger + response from system under test. By using attribute 'value', you can configure a number of transactions. Attribute 'maxThreadNumber' says what is the maximum number of threads Jagger engine is allowed to create, to provide the requested load. By default it equals 4000. You can change this value in [property file](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html). If attribute 'warmUpTime' is set, load will increase from 0 to the value for this time.
Example : 
```
     <load xsi:type="load-tps" value="100" maxThreadNumber="1000" warmUpTime="10s"/>
```

* `load-rps`
This type of load imitates an exact number of requests per second. Where request is invoke from Jagger. By using attribute 'value', you can configure a number of requests. Attribute 'maxThreadNumber' says what is the maximum number of threads Jagger engine is allowed to create, to provide the requested load. By default it equals 4000. You can change this value in [property file](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html). If attribute 'warmUpTime' is set, load will increase from 0 to the value for this time.
Example : 
```
     <load xsi:type="load-rps" value="100" maxThreadNumber="1000" warmUpTime="10s"/>
```

* `load-threads`
This type of load provides an exact count of threads and with exact delay (milliseconds) between invokes (by default - 0), which will load your targets. 
Example :
```
     <load xsi:type="load-threads" count="5" delay="10"/>
```

* `load-user-groups`
This load is a list of elements `user`. Every such element imitates a group of threads. Threads will start sequentially. Thus you are able to create load ramp-up and rump-down with this load type.
You can configure a number of threads by attributes. `count` is a goal number of threads. `startIn` is a delay (milliseconds) before first thread will start. `startBy` - interval (milliseconds) between starting new thread(s).`startCount` describes how many threads to start during every iteration. `life` describes how long threads will be alive (string of type "1m" or "1h", etc). **Since version 1.2.5:** You can set optional attribute `delay` to specify delay in milliseconds between invocations (requests to system under test).
Example : 
```
     <load xsi:type="load-user-groups">
          <user count="45" startCount="45" startIn="0" startBy="0" life="2h"/>
          <user count="5" startCount="5" startIn="0" startBy="0" life="2h"/>
     </load>

     <!-- Since ver. 1.2.5 possible to set delay between invocations. One second in this example -->
     <load xsi:type="load-user-groups" delay="1000">
          <user count="45" startCount="45" startIn="0" startBy="0" life="2h"/>
          <user count="5" startCount="5" startIn="0" startBy="0" life="2h"/>
     </load>

```
**Note:** `startCount` and `startBy` will be used to calculate slew rate (how many users should be invoked per second). Jagger will try to keep this slew rate during creation of new users

* `load-user-group`
This load imitates one user group. See type `load-user-groups`. 
Example:
```
     <load xsi:type="load-user-group" count="10" startCount="10" startIn="0" startBy="0" life="10m"/>

     <!-- Since ver. 1.2.5 possible to set delay between invocations. One second in this example -->
     <load xsi:type="load-user-group" count="10" startCount="10" startIn="0" startBy="0" life="10m" delay="1000"/>
```

* `load-invocation` 
This type of load provides an exact number of invocations. Attribute `exactcount` says - how much invocations jagger have to execute, attribute `threads` - how much threads jagger will use. `delay` is a time(milliseconds) between invocations. By default it equals 0. 
**Since version 1.2.3:** When optional attribute `period` is set, load will be repeated periodically. Period value should be greater than one second. If set, 'exactcount' number of invokes will be repeated every 'period'. If not set jagger creates load with 'exactcount' of invokes single time. 
Examples :
```
    <!-- 1000 invokes with five threads. Delay between invokes - 500ms -->
    <load xsi:type="load-invocation" exactcount="1000" threads="5" delay="500"/>  

    <!-- 1 invoke with single thread repeating every 15 minutes -->
    <load xsi:type="load-invocation" exactcount="1" threads="1" period="15m"/> 

    <!-- 100 invokes with five threads repeating every 30 seconds. Delay between invokes - 100ms -->
    <load xsi:type="load-invocation" exactcount="100" threads="5" delay="100" period="30s"/>    
```
**Note:** When load type `load-invocation` is applied, Jagger creates number of threads equals to `threads` and distributes number of invocations equals to `exactcount` for all threads at the very beginning of the test. 

***
Example of `load` component usage -

```
     <test id="jaggerPage" testDescription="jaggerPageTest">
          <load xsi:type="load-tps" value="100" maxThreadNumber="1000"/>
          <termination xsi:type="termination-iterations" iterations="1000" maxDuration="2h"/>
     </test>
```

To stop load in certain time you need to configure [[termination]]