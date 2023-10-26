<!-- START doctoc -->
#### Table of contents
  - [Overview](#overview)
- [Cloud configuration](#cloud-configuration)
  - [Pre-requisites for Connecting to Azure](#pre-requisites-for-connecting-to-azure)
    - [Obtaining Client ID](#obtaining-client-id)
    - [Setting up permissions](#setting-up-permissions)
  - [Connection setup](#connection-setup)
<!-- END doctoc -->

**Note**: This feature is available in [Ultimate](Ultimate-Edition.md) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

**Note: This functionality is available in [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.**
### Overview

## Cloud configuration
DBeaver offers enhanced capabilities for managing and connecting to Azure databases directly from the DBeaver
interface. The processes for creating and modifying connections are comprehensively detailed in
the [Cloud Explorer article](Cloud-Explorer). This guide explains the essential steps and requirements to connect
to an Azure database using DBeaver.

You have to provide just the ID of the application (client) that is used for
authentication and database access.
### Pre-requisites for Connecting to Azure

#### Obtaining Client ID

Obtaining the **Client_id** is vital to initiating the connection to Azure. You can acquire the **Client_id** by
registering your application with Azure. Detailed guidance for this registration process can be found
in [detailed Microsoft guide](https://learn.microsoft.com/en-us/azure/healthcare-apis/register-application).

#### Setting up permissions

Before you connect, ensure your Azure account is assigned the right roles and permissions. Properly setting up permissions on the Azure portal can help avoid potential access issues during the connection process. For more information on configuring roles and permissions, please consult the [Azure roles guide](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/getting-started-with-database-engine-permissions?view=sql-server-ver16).

### Connection setup

1. Click on the Cloud Explorer button ![](images/ug/cloud-explorer/cloud-explorer-button.png) or
   navigate to **Database** -> **Cloud Explorer** in the menu.

2. Navigate to the Microsoft Azure section and enter your **Client_id**.  

   ![](images/ug/cloud-explorer/azure-cloud-configuration.png)  

3. Click on **Apply and Close**. This action will save your input and close the settings window.

4. Once you have completed the previous step, you will notice **Azure configuration** appear in your configurations. This means
   you have successfully set up your **Client_id**, and Azure recognizes your application.

   ![](images/ug/cloud-explorer/azure-cloud-services.png)

5. Select the database you want to connect to within the drop-down menu. This action initiates the process of connecting your selected database to DBeaver.

6. You will be redirected to the Microsoft authentication page. Here, you need to enter your login details.

7. After successful authentication, return to DBeaver to continue working with your connected database.


