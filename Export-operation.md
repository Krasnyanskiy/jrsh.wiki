The Export operation is used to export resources from the [JRS](http://community.jaspersoft.com/project/jasperreports-server). You can specify which resource you want to export, and it is also possible to specify where you want to save it. Similar to the Import operation, you can specify the arguments:

* User Roles
* Include Audit Events
* Include Monitoring Events
* Include Access Events
* Repository Permissions

For further information about export arguments you can refer to the official Jasper Web Services [documentation](http://community.jaspersoft.com/documentation/tibco-jasperreports-server-web-services-guide/v60/v2import-service).

## Syntax

Export repository:
```bash
$> export repository "/public/Samples/Reports/RevenueDetailReport"
```
Export repository with specifying export arguments:
```bash
$> export repository "/public/Samples/Reports/RevenueDetailReport" \ 
   "with-include-access-events" "with-user-roles"
```
Export repository with specifying an export file:
```bash
$> export repository "/public/Samples/Reports/RevenueDetailReport" \
   to "/Users/alex/jrs/downloads/export.zip"
```

## Syntax for Windows

```bash
$> export repository "/public/Samples/Reports/RevenueDetailReport" \
   to "C:\\Users\\krasnyanskiy\\downloads\\export.zip"
```