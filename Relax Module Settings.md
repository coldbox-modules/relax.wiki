And here are the settings that you can modify:

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| apiLocationPath | instantiation path | true | *#moduleMapping#.resources* | The instantiation path prefix to the location where all your Relaxed services are defined under. By default it looks at the resources folder in the module. |
| defaultAPI | folderName | true | myapi | The name of the folder that holds the default API to load when Relax loads. By default it points to our sample api declaration. |
| maxHistory | numeric | true | 10 | The default number of history items to keep on a stack when making requests via the RelaxURL. |
| relaxLogs | struct | true | --- | The structure used to configure the RelaxLogs log viewer integration. |