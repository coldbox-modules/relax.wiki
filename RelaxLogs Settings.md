RelaxLogs structure settings:

| Setting | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| datasource  | srting | true | --- | The datasource registered in the ColdFusion administrator to use for connectivity |
| table | string | true | --- | The database table where all the log entries are located in. |
| adapter | string | true | --- | The adapter to use for talking to the correct database implementation. The available adapters are:<ul><li>mysql</li><li>mssql</li><li>postgres</li><li>oracle</li></ul> |
| maxrows  | numeric | true | 50 | The maximum number of rows to retrieve in the RelaxLogs as paging is provided. |
| bandGap | numeric | true | 3 | The number of pages to display left and right of the paging carrousel when paging is provided. |


> **INFO** To use the RelaxLogs you will need to make some configuration adjustments. Essentially, you need to configure RelaxLogs to work with a database table with columns specified by the LogBox [Database Appender](http://wiki.coldbox.org/wiki/LogBox.cfm#DBAppender). 

