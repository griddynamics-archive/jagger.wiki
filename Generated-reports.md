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

You can compare current session with some other session within *report* tag in `test.suit.conf.xml` file.

     <report ... >
         <session-comparators baselineId="3" strategy="worstCase">
         </session-comparators>
     </report> 

Where *baselineId* is ID of session to compare to, *strategy* is strategy of comparing. Currently only *worstCase* strategy occurs. 

