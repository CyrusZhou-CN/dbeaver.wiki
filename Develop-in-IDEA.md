<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Instructions](#instructions)
  - [Opening DBeaver in IDEA](#opening-dbeaver-in-idea)
  - [Additional steps for Cloudbeaver](#additional-steps-for-cloudbeaver)
- [Troubleshooting](#troubleshooting)
<!-- END doctoc -->

### Overview

DBeaver is built on the [Eclipse Platform](https://projects.eclipse.org/projects/eclipse.platform), making
the [Eclipse IDE](https://www.eclipse.org/downloads) a logical choice for its development. However, many developers 
prefer the [IntelliJ IDEA](https://www.jetbrains.com/idea/).

In this guide, we aim to demonstrate how to open the DBeaver project in IDEA, write and compile code, and, most
importantly, run and debug the application, leveraging the excellent Java debugger available in IDEA.

### Instructions

Opening the project and understanding its module structure in IDEA is relatively straightforward. The complexity arises
when attempting to run or debug the project, as this process requires an Eclipse runtime workspace, a feature exclusive
to the Eclipse IDE that IntelliJ IDEA does not support.

#### Opening DBeaver in IDEA

1. Create a folder where you will clone DBeaver repositories.
   > **Note**: all repositories must be located in the same folder. For example, name it `dbeaver-ce`.
2. Navigate to the created folder using the command: `cd dbeaver-ce`.
3. Clone the DBeaver repository with: `git clone https://github.com/dbeaver/dbeaver.git`.
4. Clone the IDEA generator with: `git clone https://github.com/dbeaver/idea-rcp-launch-config-generator.git`.
5. Clone the common components with: `git clone https://github.com/dbeaver/dbeaver-common.git`.
   > **Tip**: Optionally, for documentation purposes, clone the WIKI repository
   with: `git clone https://github.com/dbeaver/dbeaver.wiki.git` (skip this step if you do not need the WIKI).
6. Execute the `generate_workspace` script in either the dbeaver or CloudBeaver repo, depending on the workspace you need.
     Once dependencies are downloaded and IDEA configs created, the folder `dbeaver-workspace` will appear. The IDEA configuration, by default, will be generated in `dbeaver-workspace/dbeaver-ce` or `dbeaver-workspace/dbeaver/cloudbeaver-ce`, which can be opened in IntelliJ IDEA. 
7. Launch IDEA and open the idea project in the folder. it should contain all launch configurations
8. Before compiling, you will need to build parser grammar files. To do this, locate `org.jkiss.dbeaver.model.lsm` in
   your Project. Right-click on the module and select **Open In -> Terminal**. Then, execute `mvn clean install` in the
   terminal.
9. For DBeaver, everything is set up and ready. Hit <kbd>CTRL+F9</kbd> and wait. CloudBeaver requires the additional steps below to launch properly

#### Additional steps for Cloudbeaver
1. To launch CloudBeaver, we first need to execute the `build.sh` or `build.bat` script in `cloudbeaver/deploy`.
2. After the script execution `cloudbeaver` folder will appear. Create the `opt` folder in the root directory and copy it there.
   
   ![](images/development/idea/project-structure.png)

### Troubleshooting

If you encounter problems, do not hesitate to double-check your configuration and try again. If you're still 
experiencing issues, feel free to ask for help at [tickets](https://github.com/dbeaver/dbeaver/issues).