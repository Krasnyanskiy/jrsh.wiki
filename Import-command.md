### Description
Use the following command to upload a catalog as a zip file and import it with the given options. Specify options as subcommands. You must be authenticated as the system admin (superuser) to use the command. Jaspersoft does not recommend uploading files greater than 2 gigabytes.

### Subcommands
With subcommands you can specify the way of command execution. If you want to not specify subcommand just don't add it.
* with-audit-events
* with-access-events
* with-monitoring-events
* with-events

### Usage
```bash
jrs <options> import <options> <file name> <first-subcommand> <second-subcommand> ... <last-subcommand>
```
Real example
```bash
jrs --server http://54.163.3.100/jasperserver-pro --username superuser --password superuser 
    import --zip /Users/alexkrasnyaskiy/test/test-import-data.zip
    with-access-events
```
