Let's open the module's configuration file *ModuleConfig.cfc* and see what we can modify in it. Look for the settings structure, this is the configuration structure for the Relax module and you have some control over it. Below is the default configuration structure:

```javascript
// Relax Configuration Settings
settings = {
    // Relax Version: DO NOT ALTER
    version = this.version,
    // The location of the relaxed APIs, in instantiation path
    apiLocationPath = "#moduleMapping#.resources",
    // Default API to load
    defaultAPI = "myapi",
    // History stack size, the number of history items to track in the RelaxURL
    maxHistory = 10,
    // logbox integration information needed for log viewer to work
    // this means that it can read tables that are written using the logbox's DB Appender.
    relaxLogs = {
        // THE CF DATASOURCE NAME
        datasource = "relax",
        // THE DB TO USE FOR LOGS, AVAILABLE ADAPTERS ARE: mysql, mssql, postgres, oracle
        adapter = "mysql",
        // THE TABLE WHERE THE LOGS ARE
        table   = "api_logs",
        // PAGING MAX ROWS
        maxRows = 50,
        // PAGING CARROUSEL BANDGAP
        bandGap = 3
    }
};
```

