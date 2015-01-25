### Usage

```bash
jrsh <server_options> export <options>
```
#### List of export options
You could specify such option as
* `all`
* `<path>`
* `user`
* `role`

If you'll specify an `all` option
```bash
jrsh <server_opts> export all
```
you'll get a `zip file` with exported JRS configuration. Similarly, you can get some particular resource if you specify a `<path>`
```bash
jrsh <server_opts> \ 
export "/public/Samples/Dashboards/2._Performance_Summary_Dashboard"
```
JRSH provides you an opportunity to add some additional keys to the `<path>` option as you may see in example below

```bash
jrsh <server_opts> \ 
export "/public/Samples/Dashboards/2._Performance_Summary_Dashboard" \ 
without-events
```
#### Additional keys for the `<path>` option
* without-users-and-roles
* without-access-events
* without-audit-events
* without-monitoring-events
* without-events

It is also possible to get any role as resource
```bash
jrsh <server_opts> export role "MyOrg/ROLE_ADMIN"
```
And JRSH supports as well export of users
```bash
jrsh <server_opts> export user "jasperadmin"
```
 
#### Real life example
```bash
jrsh \
--server "http://54.163.3.100/jasperserver-pro" \ 
--username "superuser" \
--password "superuser" \
export "/public/Samples/Reports" \
without-users-and-roles
```


## Description

Use the following command to download an exported resource or resources as a zip file. Please notice that you must be authenticated as the system admin (superuser) for the export services.

