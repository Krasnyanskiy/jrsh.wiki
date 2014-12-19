### Description

Use the following command to show resource tree or server meta information.

### Available subcommands
With subcommands you can specify the way of command execution. Notice that each subcommand represents a single option.
* server-info
* repo

### Usage
```bash
jrs <options> show [subcommands with options]
```
Real example

```bash
jrs -s "http://54.163.3.100/jasperserver-pro" -u "admin" -p "secret" \
show resources --path "/public/monitoring/reports"
```
or
```bash
jrs -s "http://54.163.3.100/jasperserver-pro" -u "admin" -p "secret" \
show server-info --version --edition
```