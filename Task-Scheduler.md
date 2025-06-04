<!-- frontmatter client=Desktop description="Learn how to use Task Scheduler, a feature that lets you schedule and automate routine tasks." keywords="dbeaver task scheduler, dbeaver schedule tasks" headline="DBeaver Documentation | Task Scheduler" -->
<!-- META products: [EE, UE, TE] -->
> **Note**: This feature is available in [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Task scheduling](#task-scheduling)
  - [Schedule tasks](#schedule-tasks)
  - [Edit scheduled tasks](#edit-scheduled-tasks)
  - [Remove scheduled tasks](#remove-scheduled-tasks)
  - [Scheduling specifics for macOS and Linux](#scheduling-specifics-for-macos-and-linux)
- [View scheduled tasks in system tools](#view-scheduled-tasks-in-system-tools)
  - [Windows](#windows)
- [macOS and Linux](#macos-and-linux)
- [Monitoring task execution](#monitoring-task-execution)
- [Running tasks from the command line](#running-tasks-from-the-command-line)
- [Troubleshooting](#troubleshooting)
  - [User Authentication and Corporate Security](#user-authentication-and-corporate-security)
  - [Windows scheduler overview](#windows-scheduler-overview)
  - [Windows scheduler errors](#windows-scheduler-errors)
    - [Excluding the COM-based scheduler (using legacy scheduler)](#excluding-the-com-based-scheduler-(using-legacy-scheduler))
    - [Incorrect date format](#incorrect-date-format)
  - [macOS scheduler errors](#macos-scheduler-errors)
    - [Unable to read or write to crontab](#unable-to-read-or-write-to-crontab)
  - [Tasks from password protected projects cannot be run](#tasks-from-password-protected-projects-cannot-be-run)
  - [Console task execution without password interruptions](#console-task-execution-without-password-interruptions)
<!-- END doctoc -->

### Overview

DBeaver lets you schedule tasks to run automatically. It supports **Windows Task Scheduler** on Windows and **cron** on macOS and Linux. You can also schedule tasks manually [from the command line](#running-tasks-from-the-command-line).

> **Tip**: For details,
> see [Windows Task Scheduler](https://learn.microsoft.com/windows/win32/taskschd/task-scheduler-start-page) for Windows
> or [cron](https://man7.org/linux/man-pages/man5/crontab.5.html) for macOS and Linux.

### Task scheduling

Open the **Database Tasks** view:

- From the main toolbar, click the **Show View (Database Tasks)** icon(![](images/ug/tools/task-main-toolbar.png)).
    
    > **Note** The toolbar is customizable. For further information, refer
    > to [Toolbar Customization](Toolbar-Customization) article.

- From the main menu, select **Window -> Database Tasks**.
- From the main menu, select **Database -> Tasks -> Database Tasks**.

#### Schedule tasks

1. Select the task to schedule and open the scheduling dialog:

   - Right-click the task and select **Scheduler -> Schedule task**:  
    
       ![](images/ug/tools/task-schedule-menu.png)

   - Or, select the task and click the **Schedule task** icon (![](images/ug/tools/task-schedule-icon.png)) in the **Database Tasks** toolbar.

2. In the scheduler dialog, configure your task schedule:

   - **Set task frequency**: choose how often your task runs - `Minutely`, `Hourly`, `Daily`, `Weekly`, or `Monthly`.
   - **Define recurrence period**: set how often the task repeats within your selected frequency.
   - **Specify start time (`Daily`, `Weekly`, or `Monthly` only)**: set a specific time when the task should start.

       ![](images/ug/tools/task-schedule-settings-monthly.png)

3. Click **Schedule** to save your settings. You'll see a confirmation when scheduling succeeds.

    ![](images/ug/tools/task-schedule-success.png)

If an error occurs, DBeaver shows an error message. To investigate, see the [Error Log](Log-files).

#### Edit scheduled tasks

Right-click the task and select **Edit scheduled task** to change frequency, recurrence, or start time.

#### Remove scheduled tasks

Right-click the task and select **Remove schedule** to delete it.

#### Scheduling specifics for macOS and Linux

On macOS and Linux, scheduling uses **cron**, which has limitations:

- For hourly tasks, you can only set minutes. For example, if you set the minute to `42`, your task runs at `1:42 PM`,
  `2:42 PM`, and so on.

- You can't set start dates or precise seconds. Even if you select seconds in the UI, exact timing isn't
  guaranteed - tasks run approximately at the chosen time.

- On macOS `10.15` or newer, when you schedule for the first time, macOS asks you to confirm permission
  for DBeaver to access system scheduler settings (**crontabs**):

    ![](images/ug/tools/task-schedule-macos-permissions.png)

    Click **Allow** to allow task scheduling.

### View scheduled tasks in system tools

You can check scheduled tasks created by DBeaver directly in your operating system.

#### Windows

DBeaver tasks are stored in **Windows Task Scheduler**. To view them:

1. Open **Windows Task Scheduler**.
2. Expand the task library, and select the `DBeaver` folder.

    ![](images/ug/tools/task-schedule-windows-task-manager.png)

You can also quickly open the task in Task Scheduler from DBeaver. Right-click the task in the tasks view, and
select **Open scheduler settings**.

### macOS and Linux

Scheduled tasks use **cron**. You can check scheduled tasks from the terminal:

```
crontab -l
```

You can also quickly open the task in Task Scheduler from DBeaver. Right-click the task in the tasks view, and
select **Open scheduler settings**.

### Monitoring task execution

Monitor scheduled task execution in the task view. Task logs appear on the right side.

Double-click a log entry to see detailed execution information, including errors and warnings:

![](images/ug/tools/task-run-logs.png)

DBeaver stores these logs in your [workspace](Workspace-Location) under `.metadata/task-stats`.

### Running tasks from the command line

Execute scheduled tasks immediately using the DBeaver [command line](Command-Line) interface.

Use the `-runTask TASK_ID` parameter to launch a saved task:

```
-runTask @projectName:taskName
```

If your workspace contains only one project, you can skip `@projectName`.

On Windows, run tasks using the `dbeaver-cli` executable.

> **Tip**: If you use the `dbeaver` executable instead, add the `-nosplash` parameter to avoid showing the splash
> screen.


### Troubleshooting

Resolve common task scheduler errors with the following tips.

#### User Authentication and Corporate Security

When you:

- Enable enterprise security for database credentials.
- Use mail server authentication to send data transfer results.

These settings won’t work in scheduled tasks by default. You can switch to OS-specific encryption to fix this. This
method doesn’t use the Master password, so it’s slightly less secure. Credentials are still encrypted but could be at
risk if someone gets access to your computer.

![](images/ug/Security-preferences.png)

To enable OS-specific encryption:

1. Go to **Preferences -> General -> Security**.
2. Switch from **Master password** to **Integrated security**.

> For more details on configuring security, see [Security](Security).

#### Windows scheduler overview

Windows scheduler supports two implementations in DBeaver:

- **COM-based (default)**: Uses the COM API, offering greater flexibility and better Unicode support.
- **CLI-based (legacy)**: Uses `schtasks.exe`, but can have issues with locale-dependent formats and Unicode names.

The COM-based scheduler is default starting from DBeaver EE 21.1.

#### Windows scheduler errors

##### Excluding the COM-based scheduler (using legacy scheduler)

If you see an error containing `com.sun.jna.platform.win32.COM.COMException`, switch to the legacy scheduler:

1. Open `dbeaver.ini`.

    > **Tip**: To find `dbeaver.ini`,
    see [How to locate dbeaver.ini](Configuration-files-in-DBeaver#how-to-locate-the-dbeaver-ini).

2. Add this line below the `-vmargs` line:

    ```
    -Ddbeaver.scheduler.windows.legacy=true
    ```

##### Incorrect date format

If you get an error like this:

```
ERROR: Invalid Start Date (Date should be in %some_format% format).
```

Set the correct date format manually:

1. Open `dbeaver.ini`.
2. Add this line below the `-vmargs` line (replace `%some_format%` with the format shown in your error message):

    ```
    -Ddbeaver.scheduler.windows.dateFormat=%some_format%
    ```

> **Tip**: This setting is available from DBeaver Enterprise 7.3.4 EA and may be removed in the future.

#### macOS scheduler errors 

##### Unable to read or write to crontab

When scheduling tasks on macOS 10.15 or later, you may get this error:

```
Unable to read or write to crontab
```

macOS requires permissions to edit system scheduler settings (**crontabs**). If permissions weren't granted:

Restart DBeaver and schedule the task again. macOS should prompt for permissions automatically.

If that doesn’t help, manually grant **Full Disk Access**:

1. Open **System Settings** -> **Privacy & Security** and select **Full Disk Access**.
2. Unlock settings (click the lock icon and enter your password).
3. Click **+**, find DBeaver, and click **Open**.

#### Tasks from password protected projects cannot be run

You need to pass a password for one or more projects via the command-line interface.

To do so, you need to set the `dbeaver.project.password` parameter in [the external configuration file](Admin-Variables#declare-external-variables-in-a-file) like so:

```
# You can specify a single password for all projects:
dbeaver.project.password=p4$$w0rd

# Otherwise, you can specify a list of passwords for given projects:
dbeaver.project.password=@General:p4$$w0rd,@Other:12345
```

The syntax for a single entry is `@ <name of the project> : <password of the project>`; others are separated by the `,` symbol.

Please note that `@` and `:` symbols are mandatory.
#### Console task execution without password interruptions

For tasks executed in console mode, such as sending automated emails, consider enabling the Automation (console)
setting. This setting allows for uninterrupted task performance, preventing continuous password prompts during
operation. Only enable this on machines where task execution is critical and security can be controlled.

> **Tip**: For setup and management details, see [Automation security](Automation-Security).