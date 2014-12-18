### Description
Use the following command to upload a catalog as a zip file and import it with the given options. Specify options as subcommands. You must be authenticated as the system admin (superuser) to use the command. Jaspersoft does not recommend uploading files greater than 2 gigabytes.

### Available subcommands
With subcommands you can specify the way of command execution. Notice that each subcommand represents a single option.
* with-audit-events
* with-access-events
* with-monitoring-events
* with-events

If you don't want to specify a subcommand just don't add it.
### Usage
```bash
jrs <options> import <options> <file> [sequence of subcommands]
```
Real example
<span style="font-size: 4px !important;">
jrs -s http://54.163.3.100/jasperserver-pro -u admin -p secret import -z /Users/alexkrasnyanskiy/test/test-import-data.zip with-access-events
</span>