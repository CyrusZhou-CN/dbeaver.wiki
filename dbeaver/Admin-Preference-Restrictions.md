<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Setting up restricted functionalities](#setting-up-restricted-functionalities)
  - [Modifying the configuration file](#modifying-the-configuration-file)
    - [System control variables](#system-control-variables)
  - [Using Windows Registry](#using-windows-registry)
    - [Registry settings](#registry-settings)
<!-- END doctoc -->


### Overview

This guide outlines the steps for enhancing security and control in DBeaver by restricting specific functionalities. 

For Windows, Mac, and Linux, restrictions in the `dbeaver.ini` file can be implemented, while Windows users can also leverage the Registry for additional control.

### Setting up restricted functionalities

Follow the appropriate steps based on your operating system and preference.

#### Modifying the configuration file

1. Navigate to the directory containing the `dbeaver.ini` file.
2. Use a text editor to open the configuration file.
3. Add settings from the [table below](#system-control-variables) based on desired restrictions.
4. Save the edited file.
5. Restart DBeaver to apply changes.

##### System control variables

| Name                                 | Type    | Default value | Allowed values  | Description                                                                |
|--------------------------------------|---------|---------------|-----------------|----------------------------------------------------------------------------|
| `-Dpolicy.data.export.disabled`      | Boolean | `false`       | `true`, `false` | Restricts ability to export data from databases.                           |
| `-Dpolicy.software.install.disabled` | Boolean | `false`       | `true`, `false` | Blocks ability to install new software and access the Eclipse marketplace. |
| `-Dpolicy.software.update.disabled`  | Boolean | `false`       | `true`, `false` | Prevents ability to check for DBeaver updates.                             |


#### Using Windows Registry

1. Open the Registry Editor by typing `regedit` in the Run dialog (<kbd>Win + R</kbd>).
2. Navigate to the following path in the Registry: `HKEY_CURRENT_USER\Software\DBeaver Corp\DBeaver\policy`
3. Create a new value for each setting, from the [table below](#registry-settings) based on desired restrictions.
4. Exit the Registry Editor and restart DBeaver to apply the changes.

> **Important:** Editing the Windows Registry can significantly affect your system. Always make sure to back up the registry before making any changes. For more information on how to work with the Windows Registry, refer to the [Microsoft Documentation on Registry Editing](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry).

##### Registry settings

| Registry key                       | Type   | Allowed values                                                                                                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|------------------------------------|--------|------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `policy.data.export.disabled`      | DWORD  | `0`, `1`                                                                                                               | `1` disables data export, `0` enables data export.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `policy.software.install.disabled` | DWORD  | `0`, `1`                                                                                                               | `1` blocks software installation and marketplace access, `0` allows it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `policy.software.update.disabled`  | DWORD  | `0`, `1`                                                                                                               | `1` prevents checking for updates, and `0` enables update checks.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `policy.master.password.disable`   | DWORD  | `0`, `1`                                                                                                               | `1` disables master password, `0` enables master password.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `policy.master.password.policy`    | REG_SZ | `{"minLength": int, "minLetterCount": int, "minNumberCount": int, "minSymbolCount": int, "requireMixedCase": boolean}` | Specifies the master password policy configuration. This is an optional setting, applicable only when the `policy.master.password.disable` policy is enabled. <br> `minLength` sets the minimum length (default: `8`),<br> `minLetterCount` determines the minimum number of letters (default: `1`),<br> `minNumberCount` establishes the minimum number of digits (default: `1`),<br> `minSymbolCount` sets the minimum number of symbols (default: `0`),<br> `requireMixedCase` sets if mixed case letters are required (default: `true`). |