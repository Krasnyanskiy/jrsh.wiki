### Usage

```bash
>>> export <options>
```
#### List of export options
* `all`
* `<path>`
* `user`
* `role`
If you'll specify an `all` option
```bash
export all
```
you'll get a `zip file` with exported JRS configuration, and it would be saved into your current app folder. Similarly, you can get some particular resource if you'll specify a `<path>` as shown in the example below
```bash
export "/public/Samples/Dashboards/2._Performance_Summary_Dashboard"
```
JRSH provides you an opportunity to add some additional keys to the `<path>` option as you may see in example below
```bash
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
export role "MyOrg/ROLE_ADMIN"
```
And JRSH supports as well export of users
```bash
export user "jasperadmin"
``` 
#### Real life example
```bash
export "/public/Samples/Reports" without-users-and-roles
```
## Description
Use the following command to download an exported resource or resources as a zip file. Please notice that you must be authenticated as the system admin (superuser) for the export services.

