# Overview
This page describes how configuration works for Script Control Panel application.

If you are looking for latest stable release is located [here](https://github.com/szymciogrosik/script-control-panel/releases/latest).

For first run of application you don't need any configuration, but if you want to configure your app for your purposes you have to provide some configuration files. All of them are described in this page.

In the latest release you can find also example configuration, which you can use (example-config.zip).

# Configuration files
This chapter contains information about configuration files.

## File types
We have two prefixes (FILE_TYPE) of configuration files. Each configuration file needs to start from one of those prefixes:
- default* - configuration prepared f.e. by your project, can be shared between all team members through f.e. GIT,
- my_own* - your own configuration. Override default commands, and visibility settings. Should be excluded from GIT. Contains only elements which are different from 'default*' config.

## Way of loading them
Firstly application loading 'default*' configuration files. Then loading 'my_own*', if there are any changes then adjusting default configuration.

## Configuration file *settings.json
This file ('<FILE_TYPE>_settings.json') contains settings for application.

File have a structure:

```json
{
    "settings": [
        {
            "key": "KEY", <STRING | setting key>
            "value": "VALUE", <STRING | setting value>
            "description": "Description to present", <STRING | description of setting>,
            "editable": false <BOOLEAN | default true | allow for editing or not>
        }
    ]
}
```

All allowed settings:

| **Key**                    | **Default value**                 | **Editable as default** | **Description**                                                                                                                                                       |
|----------------------------|-----------------------------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **APP_NAME**               | Script control panel              | true                    | Name displayed in the application                                                                                                                                     |
| **CONFIG_DIR**             | config                            | false                   | Custom path to configuration directory                                                                                                                                |
| **TMP_DIRECTORY**          | tmp                               | false                   | Custom path to temporary directory, used for downloading updates                                                                                                      |
| **JAVA_PATH**              |                                   | true                    | Custom path to Java 17+ bin directory                                                                                                                                 |
| **BASH_PATH**              | C:/Program Files/Git/git-bash.exe | true                    | Installed GIT bash location                                                                                                                                           |
| **ALLOW_PRE_RELEASES**     | false                             | true                    | Allow for downloading pre-releases (can be unstable)                                                                                                                  |
| **ALLOW_FOR_UPGRADES**     | true                              | true                    | Allow for manual upgrades by user                                                                                                                                     |
| **MAX_WINDOW_HEIGHT**      |                                   | true                    | Max window height (if empty, height will be adjusted to your screen)                                                                                                  |
| **IMAGE_NAME**             |                                   | true                    | Image which displays in application. After first open application image will be automatically selected for you!<br/>After change application restart will be required |
| **PYTHON_PREFIX**          | py                                | true                    | Python script invocation prefix                                                                                                                                       |
| **APP_STYLE**              | CLASSIC                           | true                    | App style                                                                                                                                                             |
| **<YOUR_SCRIPT_PATH_VAR>** |                                   | true                    | Variable which contains path to your script. This variable will be used during buttons configuration                                                                  |

## Configuration file *files_to_load_settings.json
This file ('<FILE_TYPE>_files_to_load_settings.json') contains list of all configuration files to load by application.

File have a structure:

```json
{
    "settings": [
        {
          "key": "<YOUR_OWN_NAME_FROM_SETTINGS_FILE>" <STRING | file to load name without FILE_TYPE prefix and .json suffix>
        }
    ]
}
```

## Generic configuration file *<YOUR_OWN_NAME_FROM_SETTINGS_FILE>.json
This file ('<FILE_TYPE>_<YOUR_OWN_NAME_FROM_SETTINGS_FILE>.json') should contain one section and at least one sub-section and commands (buttons visible on UI side).
Each button can have multiple commands assigned, and those commands will be invoked at the same time.

File have a structure:

```json
[
  {
    "sectionName": "Example section name", <STRING | your section name>
    "subSections": [
      {
        "subSectionName": "Example sub-section name", <STRING | your sub-section name>
        "commands": [
          {
            "buttonName": "Example button name",
            "scriptLocationParamName": "YOUR_SCRIPT_PATH_VAR", <STRING | one of the variables with script path located in *settings.json file>
            "commands": ["example_bash.sh"], <STRING | your script command>
            "elementType": "BASH", <STRING | your element type>
            "autoCloseConsole": false, <BOOLEAN | true if console should be automatically closed after script execution>
            "popupInputDisplayed": false, <BOOLEAN | true if popup to provide parameters should be displayed>
            "popupInputMessage": "", <STRING | if popupInputDisplayed is true then this is a message for this popup>
            "description": "Example bash script", <STRING | description of the button, displayed in the tooltip>
            "visibleAsDefault": true <BOOLEAN | optional | as default true | false means that button should be hidden as default (can be make visible in settings window)>
          }
        ]
      }
    ]
  }
]
```

### Supported commands (button types) with example usage

In the configuration are only allowed following element types:

| Element type variable<br/>(elementType) | Example command to run<br/>(command) | Auto close<br/>(autoCloseConsole) | Variable with script location<br/>(scriptLocationParamName) | Popup with parameters<br/>(popupInputDisplayed) |
|-----------------------------------------|--------------------------------------|-----------------------------------|-------------------------------------------------------------|-------------------------------------------------|
| LINK                                    | www.google.com                       | Not supported                     | Not supported                                               | Not supported                                   |
| BASH                                    | example_bash.sh                      | Supported                         | Supported                                                   | Supported                                       |
| POWERSHELL                              | example_bat.bat<br/>example_pwsh.ps1 | Supported                         | Supported                                                   | Supported                                       |
| PYTHON                                  | example_python.py                    | Supported                         | Supported                                                   | Supported                                       |
| CUSTOM_COMMAND_BASH                     | echo \\\"Print this text\\\"         | Supported                         | Supported                                                   | Supported                                       |
| CUSTOM_COMMAND_POWERSHELL               | echo \\\"Print this text\\\"         | Supported                         | Supported                                                   | Supported                                       |

In example configuration zip file present in the latest release you can see how exactly looks like example fully implemented configuration.

