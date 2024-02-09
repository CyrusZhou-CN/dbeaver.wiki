<!-- META products: [CE, LE, EE, UE, TE] -->

The Session Manager in DBeaver provides you with control and visibility into your sessions, allowing you to terminate,
disconnect, view and search for sessions, as well as perform several other actions.

To open the Session Manager:

1) In the [**Database Navigator**](Database-Navigator), navigate to your desired database.

2) Go to the **Administer** section.

3) Double-click on **Session Manager** or right-click and select **View Session Manager**.

![](dbeaver/images/ug/tools/session_manager/session-manager-editor.png)

Once you have opened the **Session Manager**, you will have access to a variety of functionalities based on your database type.
To access these functionalities, you must right-click on the desired session, or select the session and use the
buttons in the bottom toolbar of the Editor. Here is a rundown of the buttons and their functionalities:

| Button                          | Image                                                                                                               | Description                                                                            |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Kill Session**                | <img src="images/ug/tools/session_manager/kill-session-button.png" style="width:73px; height:20px"/>                | Terminates the selected session forcefully.                                            |
| **Disconnect Session**          | <img src="images/ug/tools/session_manager/disconnect-session-button.png" style="width:109px; height:20px"/>         | Disconnects the selected session from the server.                                      |
| **Show Active/All Connections** | <img src="images/ug/tools/session_manager/show-all-connection-button.png" style="width:166px; height:20px"/>        | Toggles between displaying only the active sessions and all sessions in your database. |
| **Show Background**             | <img src="images/ug/tools/session_manager/show-background-connection-button.png" style="width:103px; height:20px"/> | Reveals background processes that are running in the session.                          |
| **Show Inactive**               | <img src="images/ug/tools/session_manager/show-inactive-connection-button.png" style="width:82px; height:20px"/>    | Shows the sessions that are currently inactive in your database.                       |
| **Refresh**                     | <img src="images/ug/tools/session_manager/refresh-sessions-button.png" style="width:82px; height:20px"/>            | Updates the session list to reflect the current state of the database.                 |
| **Configure Auto-Refresh**      | <img src="images/ug/tools/session_manager/configure-auto-refresh-button.png" style="width:20px; height:20px"/>      | Allows you to set up automatic refreshing of the session list.                         |
| **SQL Script**                  | <img src="images/ug/tools/session_manager/sql-button.png" style="width:44px; height:20px"/>                         | Calls a SQL script that will display sessions in a table format.                       |







