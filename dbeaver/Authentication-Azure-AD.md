<!-- META products: [LE, EE, UE, TE] -->
**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Settings](#settings)
<!-- END doctoc -->

## Overview

DBeaver comes with Azure Active Directory (Azure AD) authentication support, allowing secure access to
your databases. This article assumes that you're already registered with Microsoft Azure. 

You can find detailed information about Azure's features and capabilities in the official
[Azure documentation](https://learn.microsoft.com/en-us/azure/active-directory/fundamentals/).

![](dbeaver/images/auth_methods/Azure_AD/azure-ad-authentication-configuration.png)

## Settings

To properly configure Azure AD authentication in DBeaver, you may go through a series of steps detailed in [our guide](Azure-Cloud-Explorer).

**Note**: If you belong to an Azure AD Group, you must add the **AD Group** name to your Connection
configuration. This step, possibly requiring admin assistance, involves right-clicking on your database in the **Database
Navigator** and selecting **Edit Connection**. In the ensuing dialog, navigate to the **Connection Settings** tab and input your
**AD Group** name in the designated field.