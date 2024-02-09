<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Settings](#settings)
<!-- END doctoc -->


## Overview

DBeaver is fully compatible with the Salesforce authentication method, offering you a secure way to access your
[Salesforce](Database-driver-Salesforce) databases.

![](dbeaver/images/auth_methods/Salesforce/salesforce-authentication-configuration.png)

## Settings

**Note**: Having a security token is necessary for securely connecting to Salesforce from DBeaver. This token can be generated in your Salesforce account settings.

Here are the steps to configure Salesforce authentication:

1) From the **Authentication** dropdown menu, select the **Salesforce authentication** method.
   
2) Enter the username, password and security token that are associated with your Salesforce database in the **Username**,
   **Password** and  **Security token** fields respectively.
<br><br>**Tip**: If you check the **Save credentials locally** option, you will not be asked to input your credentials every
   time you connect.

3) Once you have input your credentials, click the **Test Connection** button to verify your settings. If everything is 
   configured correctly, DBeaver should now be able to connect to your database using the Salesforce authentication method.