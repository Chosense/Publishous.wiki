Publishous.API
==============


Configuration
-------------
The Publishous API application supports the following application settings.

|Setting|Type|Description|Example|
|-------|----|-----------|-------|
|`publishous:storage:graph:host`|string|The host name of your Gremlin endpoint|`<account>.gremlin.cosmos.azure.com`|
|`publishous:storage:graph:port`|number|The port of your Gremlin endpoint|`443`|
|`publishous:storage:graph:enableSsl`|boolean|Use SSL or not|`true`|
|`publishous:storage:graph:database`|string|The name of the database to connect to.|`Publishous`|
|`publishous:storage:graph:graph`|string|The name of the graph in the database to connect to.|`www`|
|`publishous:storage:graph:key`|string|The key to access the graph with.||


Debugging Locally
-----------------
When running the API application locally, you specify the above configuration data in the `local.settings.json` file, which should be in the root of the `Publishous.API` project. The file is not included in the source control, so you need to create it the first time you run the API project locally.

The `local.settings.json` file will then look something like this:
``` JSON
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",

    "publishous:storage:graph:host": "localhost",
    "publishous:storage:graph:port": 8901,
    "publishous:storage:graph:enableSsl": false,
    "publishous:storage:graph:database": "",
    "publishous:storage:graph:graph": "",
    "publishous:storage:graph:key": ""
  }
}
```
