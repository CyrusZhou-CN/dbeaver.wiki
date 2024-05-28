<!-- META products: [LE, EE, UE, TE] -->
**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Settings](#settings)
<!-- END doctoc -->

## Overview

DBeaver comes with Microsoft Entra ID (formerly Azure AD) authentication support, 
allowing secure access to your databases. This article assumes that you are already registered with Microsoft Azure. 

You can find detailed information about Entra's features and capabilities in the official
[Entra documentation](https://learn.microsoft.com/en-us/entra/fundamentals/).

![](dbeaver/images/auth_methods/Entra_ID/entra-id-authentication-configuration.png)

## Settings

To properly configure Azure Entra ID authentication in DBeaver, fill out the credential fields detailed in
[our guide](Azure-Cloud-Explorer#authentication-types-in-azure-cloud-explorer).

> **Note**: If you belong to an Azure Entra ID Group, you must add the **AD Group** name to your Connection
> configuration. This step, possibly requiring admin assistance, involves right-clicking on your database in the **Database
> Navigator** and selecting **Edit Connection**. In the ensuing dialog, navigate to the **Connection Settings** tab and input your
> **AD Group** name in the designated field.