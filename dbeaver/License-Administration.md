<!-- META products: [LE, EE, UE, TE] -->
**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

<!-- START doctoc -->
#### Table of contents
- [Manual license import](#manual-license-import)
- [License management automation](#license-management-automation)
  - [Put the license file to the predefined locations](#put-the-license-file-to-the-predefined-locations)
  - [Passing license file through command line](#passing-license-file-through-command-line)
<!-- END doctoc -->
### Manual license import

Commercial versions of DBeaver ask the user to import the license file if they cannot find it locally.
It is the most simple and convenient way to import the product license for individual users.

![](dbeaver/images/license-not-found.png)

### License management automation

There are several ways to automate the license management process. It makes sense for a multi-user environment.

#### Put the license file to the predefined locations

1. Install DBeaver
2. Save license text to a file. It should be named as `.dbeaver-%PRODUCT_PREFIX%-license.dat` or `.dbeaver-%PRODUCT_PREFIX%-license.txt`.
3. Add the license file to one of the following locations:
   - Windows
     - `%HOMEPATH%\`
     - `%APPDATA%\DBeaverData\workspace6\.metadata\`
     - `%AppData%/.jkiss-lm`
   - MacOS X
     - `~/` (user home)
     - `~/Library/DBeaverData/workspace6/.metadata/`
     - `~/Library/.jkiss-lm`
   - Linux
     - `~/` (user home)
     - `$XDG_DATA_HOME/DBeaverData/workspace6/.metadata/`
     - `$XDG_DATA_HOME/.jkiss-lm`
4. Launch DBeaver from Start Menu

Product prefixes:

Product name | Prefix
---|---
DBeaver Enterprise | ee
DBeaver Lite | le
DBeaver Ultimate | ue


#### Passing license file through command line

You can add the command line parameter `license <license-path>` to the DBeaver EE shortcut.
Also, you can add this parameter to the `dbeaver.ini` config file.

> **Tip**: Detailed instructions on finding `dbeaver.ini` are available
> in [our article](Configuration-files-in-DBeaver#how-to-find-configuration-files).

[Command line](Command-Line) reference.