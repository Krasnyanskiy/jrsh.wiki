### Description

Use the following command to show to obtain any resource or meta information about the server.

### Available subcommands
With subcommands you can specify the way of command execution. Notice that each subcommand represents a single option.
* server-info
* repo

If you don't want to specify a subcommand just don't add it.
### Usage
```bash
jrs <options> show <options>
```
Real example

```bash
jrs -s http://54.163.3.100/jasperserver-pro -u admin -p secret show resources --path /public/monitoring/reports
```