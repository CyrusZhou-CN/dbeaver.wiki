<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Pre-requisites for connecting to Azure](#pre-requisites-for-connecting-to-azure)
- [Application credentials](#application-credentials)
- [Set environment variables for authentication](#set-environment-variables-for-authentication)
  - [On macOS](#on-macos)
  - [On Linux](#on-linux)
  - [On Windows](#on-windows)
- [Troubleshooting](#troubleshooting)
  - [Authentication fails](#authentication-fails)
  - [Group-based authentication fails](#group-based-authentication-fails)
<!-- END doctoc -->

### Overview

DBeaver comes with Microsoft Entra ID (formerly Azure AD) authentication support, 
allowing secure access to your databases.

> The official [Entra documentation](https://learn.microsoft.com/en-us/entra/).

![](images/auth_methods/Entra_ID/entra-id-authentication-configuration.png)

### Pre-requisites for connecting to Azure

- To initiate a connection with Azure, you need to obtain your application credentials.
- Ensure your Azure account is assigned the right roles and permissions. Properly setting up
  permissions on the Azure portal can help avoid potential access issues during the connection process.

    > See our [Azure permissions](Azure-Permissions) article for more details.

### Application credentials

DBeaver supports the following variables:

| Authentication Type        | Description                                                                        | Required credentials                                                                                                                      | Additional links                                                                                                                                                                                                   |
|----------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Default credentials**    | Attempt to authenticate through several methods (env vars, CLI, managed identity). | Optionally set:<br> - `AZURE_CLIENT_ID` <br> - `AZURE_TENANT_ID` <br> - `AZURE_CLIENT_SECRET` <br> - or certificate-related vars          | [DefaultAzureCredential](https://learn.microsoft.com/en-us/azure/developer/java/sdk/authentication/credential-chains#defaultazurecredential-overview)                                                              |
| **Enterprise application** | Use credentials from your Azure Application.                                       | - `AZURE_CLIENT_ID` <br> - `AZURE_TENANT_ID`                                                                                              | [Register an app](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)                                                                                                               |
| **Client secret**          | Provide specific credentials from your Azure Application.                          | - `AZURE_CLIENT_ID` <br> - `AZURE_TENANT_ID` <br> - `AZURE_CLIENT_SECRET`                                                                 | [Use client secret](https://learn.microsoft.com/en-us/azure/industry/training-services/microsoft-community-training/public-preview-version/frequently-asked-questions/generate-new-clientsecret-link-to-key-vault) |
| **Client certificate**     | Utilize certificate-based authentication with your Azure Application.              | - `AZURE_CLIENT_ID` <br> - `AZURE_TENANT_ID` <br> - `AZURE_CLIENT_CERTIFICATE_PATH` <br> - `AZURE_CLIENT_CERTIFICATE_PASSWORD` (optional) | [Use client certificate](https://learn.microsoft.com/en-us/entra/identity-platform/certificate-credentials)                                                                                                        |

> **Note**: If you belong to an Azure Entra ID Group, you must add the **AD Group** name to your Connection
> configuration. To do this, right-click your database in the **Database Navigator**, then select **Edit Connection**.
> In the dialog that opens, go to the **Connection Settings** tab and enter your **AD group** name in the required field.

### Set environment variables for authentication

To use the credentials listed above, you need to set them as environment variables in your system.

#### On macOS

1. Open a terminal.
2. Run:
   ```bash
   launchctl setenv AZURE_CLIENT_ID VALUE
   launchctl setenv AZURE_TENANT_ID VALUE
   launchctl setenv AZURE_CLIENT_SECRET VALUE
   ```
3. Restart DBeaver.

#### On Linux

1. Open a terminal.
2. Add the following lines to your shell profile (`~/.bashrc`, `~/.zshrc`, or similar):
   ```bash
   export AZURE_CLIENT_ID=VALUE
   export AZURE_TENANT_ID=VALUE
   export AZURE_CLIENT_SECRET=VALUE
   ```
3. Apply the changes:
   ```bash
   source ~/.bashrc
   ```
4. Restart DBeaver.

#### On Windows

1. Open **System Properties -> Environment Variables**.
2. Add user or system variables:
     - `AZURE_CLIENT_ID`
     - `AZURE_TENANT_ID`
     - `AZURE_CLIENT_SECRET`
3. Restart DBeaver.

### Troubleshooting

#### Authentication fails

- Check that the **Client ID** and **Tenant ID** match the [registered application in Azure](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-add-app-roles-in-azure-ad-apps#find-the-application-id-and-directory-tenant-id).
- Make sure the user is assigned in the [Azure portal](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/assign-user-or-group-access-portal).
- Confirm the app has the required [API permissions or roles](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent).
- Make sure required [tenant-wide admin consent](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/grant-admin-consent) was granted by the user or an admin.

#### Group-based authentication fails

If you're using an Entra ID security group to connect to Azure Database for PostgreSQL and see an error like:

```
password authentication failed for user "<group-name>"
```

Check the following:

- The Entra ID user is a [member of the group](https://learn.microsoft.com/en-us/entra/fundamentals/quickstart-create-group-add-members).
- The group
  has [database access granted in PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-configure-sign-in-azure-ad-authentication#grant-database-access).
- You’re using an authentication method that supports Entra ID tokens (like **Default credentials** or **Enterprise application**).
- The access token includes group claims, and
  the [required API permissions were granted by an admin](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent).
- Enter the group name in the **Azure AD Group** field of the connection settings in DBeaver.