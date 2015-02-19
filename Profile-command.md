## Usage
```bash
>>> profile <subcommand> <option>
```
#### Available subcommands
* `load`
* `save`
* `list`
* `default`

#### Example
```bash
>>> profile load
```
When you login first time to JRS you create in-memory profile. To add that profile to your configuration, you should execute subcommand
```bash
>>> profile save <name>
```
To show all available profile names you can execute the next subcommand
```bash
>>> profile list
```
To set default profile you can use next syntax
```bash
>>> profile default "Cloud"
```
## Description
The following command makes manipulations with profile configuration. It allows you to load profile configuration, save the current profile into the configuration file and show all available profile names.

The configuration file should be in the config folder of your application. The name of that file is important. It should be `profiles.yml`. And please don't change the name.