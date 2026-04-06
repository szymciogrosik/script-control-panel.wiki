# Overview
This page describes how configuration works for Script Control Panel application.

If you are looking for latest stable release is located [here](https://github.com/szymciogrosik/script-control-panel/releases/latest).

For first run of application you don't need any configuration. You can simply edit the configuration in the UI.

But if you would like to build your own custom JSON, this page describes how to do that (the same JSON is generated as well by UI).

In the latest release you can find also example configuration, which you can use (example-config.zip) by simple uznip in the same location as exe file.
This example configuration contain all possible types of layouts and buttons.

## File types
There are two prefixes (FILE_TYPE) of configuration files. Each configuration file needs to start from one of those prefixes:
- default* - configuration prepared f.e. by your project, can be shared between all team members through f.e. GIT,
- my_own* - your own configuration. Override default commands, and visibility settings. Should be excluded from GIT. Contains only elements which are different from 'default*' config.

## Way of loading them
Firstly application loading 'default*' configuration files. Then loading 'my_own*', if there are any changes then overriding in memory a default configuration.

## Configuration file *settings.json
This file ('<FILE_TYPE>_settings.json') contains settings for application.

File have a structure:

```json
{
    "settings": [
        {
            "key": "KEY", <STRING | setting key>
            "value": "VALUE", <STRING | setting value>
            "editable": false <BOOLEAN | default true | allow for editing or not>
        }
    ]
}
```

All allowed settings:

| **Key**                    | **Default value**                 | **Description**                                                                                                                                                       |
|----------------------------|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **APP_NAME**               | Script control panel              | Name displayed in the application                                                                                                                                     |
| **APP_STYLE**              | CLASSIC                           | Application style                                                                                                                                                             |
| **IMAGE_NAME**             |                                   | Image which displays in application. After first open application image will be automatically selected for you!<br/>After change application restart will be required |
| **MAX_WINDOW_HEIGHT**      |                                   | Max window height (if empty, height will be adjusted to your screen)                                                                                                  |
| **PYTHON_PREFIX**          | py                                | Python script invocation prefix                                                                                                                                       |
| **BASH_PATH**              | C:/Program Files/Git/git-bash.exe | Installed GIT bash location                                                                                                                                           |
| **CONFIG_DIR**             | config                            | Custom path to configuration directory                                                                                                                                |
| **ALLOW_FOR_UPGRADES**     | true                              | Allow for upgrades                                                                                                                                  |
| **ALLOW_PRE_RELEASES**     | false                             | Allow for downloading pre-releases (can be unstable)                                                                                                                  |

## Configuration file *_layout_and_buttons.json
This file ('<FILE_TYPE>_layout_and_buttons.json') contains a layout configuration.

It means:
- variables with scripts location
- sections
- sub-sections
- buttons

Order of the displayed elements are the same as an order elements present in this file.

File have a structure:

```json
{
    "directories" : [ {
        "name" : "YOUR_SCRIPT_PATH_VAR", <STRING | path variable name>
        "path" : "config/scripts", <STRING | path, can be relative or absolute>
        "description" : "Location of example scripts"  <STRING | variable description>
    } ],
    "layout" : [ {
        "sectionName" : "Example section name", <STRING | your section name>
        "subSections" : [ {
            "subSectionName" : "Example subsection name", <STRING | your sub-section name>
            "commands" : [ {
                "buttonName" : "Example script", <STRING | your button name>
                "scriptLocationParamName" : "YOUR_SCRIPT_PATH_VAR", <STRING | command path variable>
                "commands" : [ "example_script.sh" ], <STRING | your command name>
                "elementType" : "BASH", <STRING | your command type>
                "autoCloseConsole" : false, <BOOLEAN | as default false | true if console should be automatically closed after command execution>
                "singleInputPopup" : { <OBJECT | optional | if popup should not be displayed then null>
                    "message" : "Provide a text to display", <STRING | message visible in the popup>
                    "defaultValue" : "default_value" <STRING | default value in the popup>
                },
                "description" : "This is example tooltip description for example button", <STRING | description of the button, displayed in the tooltip>
                "visibleAsDefault" : true <BOOLEAN | optional | as default true | false means that button should be hidden as default (can be make visible in settings window)>
            } ]
        } ]
    } ]
}
```

### Supported commands (button types) with example usage

In the configuration are only allowed following element types:

| Element type variable<br/>(elementType) | Example command to run<br/>(command) |
|-----------------------------------------|--------------------------------------|
| LINK                                    | www.google.com                       |
| BASH                                    | example_bash.sh                      |
| POWERSHELL                              | example_bat.bat<br/>example_pwsh.ps1 |
| PYTHON                                  | example_python.py                    |
| CUSTOM_COMMAND_BASH                     | echo \\\"Print this text\\\"         |
| CUSTOM_COMMAND_POWERSHELL               | echo \\\"Print this text\\\"         |

In example configuration zip file present in the latest release you can see how exactly looks like example fully implemented configuration.

### Limitations

Those configuration fields are not supported by LINK elements:
- autoCloseConsole
- scriptLocationParamName
- singleInputPopup
