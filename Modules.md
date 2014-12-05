## Introduction

You can extend the functionality of Omeka S writing an add-on component called a *module.*

## INI File

Every module must have an INI file, a file containing basic information about the module. The file must be named `module.ini` and be saved in your module's `config/` directory.

* name (required): The human-readable name of the module
* version (required): The version of the current code state
* author (optional): The author of the module
* configurable (optional): Whether the module is configurable, true or false
* module_link (optional): An absolute URL to a page about the module
* author_link (module): An absolute URL to a page about the author

```ini
name         = "My Module"
version      = "1.0"
author       = "My Organization"
configurable = true
module_link  = "http://my-organization.com/my-module"
author_link  = "http://my-organization.com"
```
