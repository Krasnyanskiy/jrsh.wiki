### Description
Use the following command to upload a catalog as a zip file and import it with the given options. Specify options as subcommands. You must be authenticated as the system admin (superuser) to use the command. Jaspersoft does not recommend uploading files greater than 2 gigabytes.

### Subcommands
With subcommands you can specify the way of command execution. If you want to not specify subcommand just don't add it.
* with-audit-events (imports audit events if they are included in the catalog)
* with-access-events (restores the date, time, and user name of last modification if they are included in the catalog to import)
* with-monitoring-events (imports audit events if they are included in the catalog)
* with-events (?)

### Usage
```bash
jrs import <options> <file name> <subcommands>
```
Real example
```bash
jrs import --zip /Users/alexkrasnyaskiy/test/test-import-data.zip
```


