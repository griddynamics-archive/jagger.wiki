#Reporting

After tests execution Jagger generates report. Reports could be generated in *pdf*(recommended) and *html* formats.
Output format could be set using properties:

    #chassis.master.reporting.report.format=PDF
    chassis.master.reporting.report.file.name=report.pdf
    chassis.master.reporting.root.report.template.location=configuration/reporting/report-container.jrxml

Or setting special tag *report* in `test.suit.conf.xml` file:

     ...
     <configuration id="my_configuration">
     ...
         <report outputReportLocation="report-name.pdf" rootTemplateLocation="configuration/reporting/report-container.jrxml" />
     </configuration>
     ...

Where *outputReportLocation* element as *chassis.master.reporting.report.file.name* property determines file name of the report, *rootTemplateLocation* element as *chassis.master.reporting.root.report.template.location* property sets name of jrxml file. Jrxml file is stylesheet file for your report.

> ! report settings in `test.suit.conf.xml` overlap properties.

###### Session Comparators

You can compare current session with some other session within *report* tag in `test.suit.conf.xml` file.

     <report ... >
         <session-comparators baselineId="3" strategy="worstCase" />
     </report> 

Where *baselineId* is ID of session to compare to, *strategy* is strategy of comparing. Currently only *worstCase* strategy occurs. 

Here You can determine your comparators:

     <session-comparators ...>
         <comparator-workload>
             <decision-maker xsi:type="decision-maker-workload-throughput"
                       fatalDeviationThreshold="0.8" warningDeviationThreshold="0.6"/>
         </comparator-workload>
         <comparator-workload>
              <decision-maker xsi:type="decision-maker-workload-ref" ref="refComparator"/>
         </comparator-workload>

         <comparator-monitoring>
              <decision-maker xsi:type="decision-maker-monitoring-stddev"
                        fatalDeviationThreshold="0.8" warningDeviationThreshold="0.6"/>
         </comparator-monitoring>
     </session-comparators>

**comparator-workload** - compares test results, it's responsible for calculating : Throughput Deviation, Total Duration Deviation, Mean Latency Deviation, StdDev Latency Deviation, Success Rate Deviation. *xsi:type="decision-maker-workload-ref* gives ability to create your own decision maker. *xsi:type="decision-maker-workload-throughput* - default decision maker. *fatalDeviationThreshold*, *warningDeviationThreshold* nothing but maximum allowable value.

> For example *Success Rate Deviation* more then *fatalDeviationThreshold* means that FATAL decision will take place. Or for example *Total Duration Deviation* more then *warningDeviationThreshold* but less then *fatalDeviationThreshold* means that WARNING decision will take place. And OK decision in other variants. It is true for every deviation.

**comparator-monitoring** - compares monitoring results.

