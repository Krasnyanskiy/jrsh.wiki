### Usage
```bash
jrs <options> import <options> <file> [sequence of subcommands]
```
Real example

```bash
jrs -s "http://54.163.3.100/jasperserver-pro" -u "admin" -p "secret" \
import -z "/Users/alexkrasnyanskiy/test/test-import-data.zip with-access-events"
```

### Description

Use the following command to upload a catalog as a zip file and import it with the given options. Specify options as subcommands. You must be authenticated as the system admin (superuser) to use the command. Jaspersoft does not recommend uploading files greater than 2 gigabytes.
