<!-- START doctoc -->
#### Table of contents
- [Opening workspace in Eclipse](#opening-workspace-in-eclipse)
- [Running and Debugging in Eclipse](#running-and-debugging-in-eclipse)
- [Sources structure](#sources-structure)
- [Notes](#notes)
  - [Include plugins in the debug info](#include-plugins-in-the-debug-info)
  - [Troubleshooting](#troubleshooting)
    - [Conflicting lifecycle mapping metadata](#conflicting-lifecycle-mapping-metadata)
    - [Resolving Tycho packaging plugin execution failure](#resolving-tycho-packaging-plugin-execution-failure)
<!-- END doctoc -->

DBeaver is an [Eclipse RCP](https://wiki.eclipse.org/Rich_Client_Platform) application.  
It consists of a set of Eclipse plugins, features, and products.

## Opening workspace in Eclipse

You will need to setup [Eclipse IDE for RCP and RAP Developers](https://www.eclipse.org/downloads/packages/release/2023-06/r/eclipse-ide-rcp-and-rap-developers). The current default Eclipse version is _2023-06_. As the build may fail on older and newer versions,
you will need to install a few additional Eclipse plugins which DBeaver depends on (and which are not included in the standard Eclipse distribution):

1. Open main menu Help -> Install New Software

2. Copy `https://p2.dev.dbeaver.com/eclipse-repo/` into the "Work with" field and press enter

3. Check all plugins and finish the installation process:

    ![](images/development/eclipse/dbv_repo.png)

4. Do the same for `http://eclipse-color-theme.github.io/update`

5. Restart Eclipse

6. Check out the DBeaver repository somewhere with the `git clone https://github.com/dbeaver/dbeaver.git` command.

7. In Eclipse run Import wizard

    ![](images/development/eclipse/context-menu-import.png)

8. Choose "Maven->Existing Maven Projects".

    ![](images/development/eclipse/import-maven-1.png)

9. Select the DBeaver checkout directory. Check all plugins and features Eclipse will find and finish the wizard.

    ![](images/development/eclipse/import-maven-2.png)

10. Eclipse will perform the project configuration process. This may take a few minutes.

    ![](images/development/eclipse/import-maven-3.png)

11. If Eclipse will ask about additional plugin install - just agree:

    ![](images/development/eclipse/import-maven-4.png)
    ![](images/development/eclipse/import-maven-5.png)
    ![](images/development/eclipse/import-maven-6.png)

12. Restart Eclipse. Eclipse will build the project automatically or you can press `Ctrl+B`

13. Switch to Hierarchical projects presentations

    ![](images/development/eclipse/eclipse-project-hierarchy.png)

14. If some modules failed to build (they will be marked with red cross) - update the Maven project

    ![](images/development/eclipse/eclipse-maven-update.png)

15. If you cannot compile and see errors "Access Restriction" in the Error log then you can turn these errors into warnings. Open context menu on the "Access Restriction" error line->Quick Fix->Configure problem severity.

## Running and Debugging in Eclipse

1. Import the DBeaver launch configuration using the Eclipse Import wizard:

    ![](images/development/eclipse/import-launch-configuration-wizard.png)
  
    ![](images/development/eclipse/import-launch-configuration.png)

2. Click on the Debug icon in the main toolbar->Debug configurations.

3. Choose DBeaver.product and click the Debug button

    ![](images/development/eclipse/debug-dialog.png)

If the product will not start with the `No application id has been found` error, try this workaround:
[https://stackoverflow.com/questions/13575695/eclipse-rcp-no-application-id-has-been-found](https://stackoverflow.com/questions/13575695/eclipse-rcp-no-application-id-has-been-found)  
> What you need to do is go to your Run Configurations (Run -> Run Configurations). Select the Plug-ins tab and then hit "Add Required Plug-ins". Apply, then Run, and it should work now.

That is it.

## Sources structure
- `docs` - some documentations (mostly outdated)
- `features` - feature descriptors. Does not contain any source code. Used to structurize the product plugins/dependencies.
- `bundles` - very base plugins (like utils)
- `plugins` - main sources location
  - `org.jkiss.dbeaver.model` - model API and base classes. Does not contain any UI dependencies, just a pure data model.
  - `org.jkiss.dbeaver.core` - main DBeaver module. Most of the base UI classes are here.
  - `org.jkiss.dbeaver.ui.app.standalone` - a relatively small module which configures standalone DBeaver application.
  - `org.jkiss.dbeaver.ui.app.eclipse` - the main Eclipse plugin. Adds some extra menus/views to the standard Eclipse IDE.
  - `org.jkiss.dbeaver.ext.*` - DBeaver extensions
- `product` - the final products (standalone and Eclipse plugin) configuration.

## Notes
Everything above covers the Community Edition version.  

### Include plugins in the debug info

Sometimes your plugins may depend on other plug-ins that are not included in the DBeaver.product.launch file.
You can check it Debug Configurations->Plug-ins tab with the button "Validate Plug-ins".
In the dialogue of the problems of the dependences appears, you can use the magic button "Add Required Plug-ins". Sometimes it solves all dependencies problems.

  ![](images/development/eclipse/debug-plugins-resolve.png)

Or you can add the necessary dependencies manually.
Small tip: If you added a new plugin and you are confident that it should work, but after the project building you do not see the changes - perhaps the plugin is not marked in the tab Plug-ins.

  ![](images/development/eclipse/debug-plugins-add.png)
  
### Troubleshooting

#### Conflicting lifecycle mapping metadata

Sometimes you may encounter `Conflicting lifecycle mapping metadata` errors.

![](images/development/eclipse/conflicting-lifecycle-mapping-metadata.png)

To solve it, you need to create the file `lifecycle-mapping-metadata.xml` in the `eclipse-workspace.metadata.plugins\org.eclipse.m2e.core` with following data:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<lifecycleMappingMetadata>
  <lifecycleMappingFilters>
    <lifecycleMappingFilter>
      <symbolicName>org.eclipse.m2e.pde.connector</symbolicName>
      <versionRange>[2.1.2,)</versionRange>
      <packagingTypes>
        <packagingType>eclipse-test-plugin</packagingType>
        <packagingType>eclipse-plugin</packagingType>
        <packagingType>eclipse-feature</packagingType>
      </packagingTypes>
    </lifecycleMappingFilter>
  </lifecycleMappingFilters>
</lifecycleMappingMetadata>
```
#### Resolving Tycho packaging plugin execution failure

Add the following to `lifecycle-mapping-metadata.xml` in the `eclipse-workspace.metadata.plugins\org.eclipse.m2e.core`
```xml
<pluginExecution>
	<pluginExecutionFilter>
		<groupId>org.eclipse.tycho</groupId>
		<artifactId>tycho-packaging-plugin</artifactId>
		<versionRange>[1.0.0,)</versionRange>
		<goals>
			<goal>package-plugin</goal>
			<goal>package-feature</goal>
		</goals>
	</pluginExecutionFilter>
	<action>
		<configurator>
			<id>org.apache.m2e.pde.connector.configurator.tycho</id>
		</configurator>
	</action>
</pluginExecution>
<pluginExecution>
	<pluginExecutionFilter>
		<groupId>org.eclipse.tycho</groupId>
		<artifactId>tycho-surefire-plugin</artifactId>
		<versionRange>[1.0.0,)</versionRange>
		<goals>
			<goal>test</goal>
		</goals>
	</pluginExecutionFilter>
	<action>
		<configurator>
			<id>org.apache.m2e.pde.connector.configurator.tycho</id>
		</configurator>
	</action>
</pluginExecution>
```