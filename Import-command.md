### Usage
```bash
jrsh <options> import <file> <options>
```
#### List of possible options
* with-audit-events
* with-access-events
* with-monitoring-events
* with-events
* with-update
* with-skip-user-update

If you don't specify any option, `import` command will be executed with default options `without-update` and `without-events`.

#### Real life example

```bash
jrsh \ 
--server "http://54.163.3.100/jasperserver-pro" \ 
--username "admin" \
--password "secret" \
import "/Users/alexkrasnyanskiy/test/test-import-data.zip" \ 
with-access-events with-monitoring-events with-update
```

### Description

Use the following command to upload a catalog as a zip file and import it with the given options. Specify options as subcommands. You must be authenticated as the system admin (superuser) to use the command. Jaspersoft does not recommend uploading files greater than 2 gigabytes.
