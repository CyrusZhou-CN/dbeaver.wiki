<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Develop and debug DBeaver in IntelliJ IDEA](#develop-and-debug-dbeaver-in-intellij-idea)
  - [Intro](#intro)
    - [Why](#why)
    - [How](#how)
  - [Instructions](#instructions)
    - [Opening DBeaver in IDEA](#opening-dbeaver-in-idea)
    - [Prepare Eclipse IDE and workspace](#prepare-eclipse-ide-and-workspace)
    - [Configuring dependencies and compiling the application](#configuring-dependencies-and-compiling-the-application)
    - [Running and debugging](#running-and-debugging)
- [Additional information](#additional-information)
  - [Can not launch DBeaver debug on macOS or Linux](#can-not-launch-dbeaver-debug-on-macos-or-linux)
- [Problems](#problems)
<!-- END doctoc -->


## Develop and debug DBeaver in IntelliJ IDEA

Well, this is a tricky part.  

### Intro

#### Why

DBeaver is based on [Eclipse Platform](https://projects.eclipse.org/projects/eclipse.platform) and it seems logical to develop it in [Eclipse IDE](https://www.eclipse.org/downloads).
However, many people find that even the latest Eclipse Java IDE is not as good and convenient as [IntelliJ IDEA](https://www.jetbrains.com/idea/download/).  
I personally also prefer to develop in IDEA - mostly because of past experience but also because of many really helpful features in it.  
Anyhow, here we will try to open the DBeaver project in IDEA, write code, compile code, run and eventually debug (as Java debugger really rocks in IDEA).

#### How

It is quite easy to open the project, see the module structure and even compile it.  
But running/debugging is the trickiest part because it requires Eclipse runtime workspace and only Eclipse IDE can create one (IDEA does not support this and nobody can blame JetBrains for that).  
So, we will still need Eclipse to configure the workspace for the debugger. But once you do this, you will no longer need to run Eclipse (until the plugin structure or versions change).  

Let's start!

### Instructions

#### Opening DBeaver in IDEA

1. Create some folder where you will clone DBeaver repositories. Note: all repositories must be located in the same folder. For example `dbeaver-ce`.
1. `cd dbeaver-ce`
1. `git clone https://github.com/dbeaver/dbeaver.git`
1. `git clone https://github.com/dbeaver/dbeaver-idea-project.git`
1. Optional: `git clone https://github.com/dbeaver/dbeaver.wiki.git` (skip it if you do not need WIKI)
1. Start IDEA->Open. select folder `dbeaver-ce/dbeaver-idea-project`
1. Now you can see the DBeaver modules structure: ![](dbeaver/images/development/idea/project-structure.png)
1. You can edit the code but you cannot compile it because there are no Eclipse dependencies configured.

#### Prepare Eclipse IDE and workspace

1. Perform all steps described in the [Develop in Eclipse](Develop-in-Eclipse) article. Use just cloned `dbeaver-ce/dbeaver` as the source root.
1. Eventually, you should be able to compile and run DBeaver from Eclipse
1. Remember where your Eclipse IDE is located (let's say `eclipse-ide-path`)

#### Configuring dependencies and compiling the application

1. Now we need to add Eclipse dependencies in the IDEA project configuration.
1. Open `File->Project structure...`.
1. Make sure you have the proper project Java SDK configured (Java 11+)
1. Go to `Global libraries`.
1. Click the "Add" button. Select Java. Select the folder eclipse-ide-path/plugins. Click the OK button, then the dialog to add the library to modules will appear. In the dialog, press "Cancel"
1. Change the library name to ECLIPSE (name and case are important)
1. Recent IDEA should add all Eclipse jars as dependencies. But in some IDEA versions you will also need to add some other folders manually:  
   - `eclipse-ide-path/plugins/org.jkiss.bundle.apache.batik*/lib`.
   - `eclipse-ide-path/plugins/org.jkiss.bundle.apache.poi*/lib`.
   - `eclipse-ide-path/plugins/org.jkiss.bundle.apache.poi*/ooxml-lib`.
   - `eclipse-ide-path/plugins/org.jkiss.bundle.jfreechart*/lib`.
   - `eclipse-ide-path/plugins/org.jkiss.bundle.sshj*/lib`.
1. If that is not enough, add all folders in `eclipse-ide-path/plugins/org.jkiss*`. Then manually download and add Mockito and JUnit.
1. Eventually you will see something like this: ![](dbeaver/images/development/idea/global-libraries.png)
1. Now, you should be able to compile the project. Just hit <kbd>CTRL+F9</kbd> and wait.

#### Running and debugging

DBeaver is an Eclipse RCP and must be started using the Eclipse Equinox Launcher bundle. This is a special jar file that resides in the Eclipse plugins folder and we need to add it to dependencies directly in order to be able to debug.

1. Add the launcher config as a jar dependency for module `dbeaver`. Locate the jar `org.eclipse.equinox.launcher_*.jar` in the `eclipse-ide-path/plugins/` folder. Like this: ![](dbeaver/images/development/idea/launcher-dependency.png)
1. Open debug configuration "Debug DBeaver Community" and change the path in the parameters `-configuration` and `-dev`.  
Replace the path before `.metadata` with a path to your Eclipse workspace. Eventually, it should look like this:  
![](dbeaver/images/development/idea/debug-config.png)
1. Click ok and run the debugger. DBeaver must start. Now you can enjoy debugging in IDEA :)
## Additional information
### Can not launch DBeaver debug on macOS or Linux
Initial launch arguments are used for Windows launch. You need to change them manually. Open debug configuration "Debug DBeaver Community" and find these parameters.
`-os
win32
-ws
win32
-arch
x86_64` You may need to replace them. Fortunately, Eclipse debug configuration uses correct arguments automatically. Open Eclipse debug configuration which you created while completing [Develop in Eclipse](Develop-in-IDEA/Develop-in-Eclipse), press `Show Command Line`. Pressing this button will open a dialog window. The dialog will contain required arguments, copy them and paste them to the IDEA debug configuration.
## Problems
Most likely, something will go wrong as these instructions are quite long. Do not be afraid to recheck the configuration and try again.
If nothing helps - do not hesitate to ask at <a href="/dbeaver/dbeaver/issues/">tickets</a>.