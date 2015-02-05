###Usage
```bash
replicate <profile-src-name> to <profile-dest-name>
```
#### Example
```bash
>>> replicate "JRS-1" to "JRS-2"
```
###Description
Use the following command to replicate JasperReports Server configuration from one JRS to another. It makes replication of whole JRS resources.

Please note that you should place the profile configuration file with name `profile.yml` into the `config` folder in your application root.
```
\config\profiles.yml
```