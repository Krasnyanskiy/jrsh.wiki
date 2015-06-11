The Import operation imports resources to [JRS](http://community.jaspersoft.com/project/jasperreports-server). You can import a zip file with resources or specify the folder with the unzipped resources to import. It is also possible to specify the import argument:

* Update
* Skip User Update
* Include Access Events
* Include Audit Events
* Include Monitoring Events
* Include Server Setting

For further information about import arguments you can refer to the official Jasper Web Services [documentation](http://community.jaspersoft.com/documentation/tibco-jasperreports-server-web-services-guide/v60/v2import-service).

Please note that Jaspersoft does not recommend uploading files greater than 2 gigabytes.

## Syntax

Import resources:
```bash
$> import "/Users/alex/folder"
```
Import an archive file:
```bash
$> import "/Users/alex/archive.zip"
```
Import resources with specifying import arguments:
```bash
$> import "/Users/alex/folder" \ 
   "with-update" \ 
   "with-skip-user-update" \ 
   "with-include-access-events"
```

## Syntax for Windows

If you use Windows OS you need to add double backslash to separate your folders or files.

```bash
$> import "C:\\Users\\krasnyanskiy\\downloads\\archive.zip"
```