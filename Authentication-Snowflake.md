<!-- META products: [CE, LE, EE, UE, TE] -->

<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Database native authentication](#database-native-authentication)
- [SSO authentication](#sso-authentication)
- [Private key authentication](#private-key-authentication)
<!-- END doctoc -->

### Overview

DBeaver supports Snowflake's password, SSO <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/>, and private key <img src="images/commercial.png" style="width:12px; height:12px; vertical-align:top; margin-top:4px;" title="This feature is available only in PRO products."/> authentication methods, giving you secure access to your [Snowflake](Snowflake) databases.

> For more details on Snowflake authentication, see [Snowflake documentation](https://docs.snowflake.com/en/user-guide).

### Database native authentication

To connect using your Snowflake username and password:

1. In the **Authentication** list, select **Database native**.
2. Enter your Snowflake **Username** and **Password**.
3. (Optional) Enter a **Role** if you use role-based access control (RBAC).
4. (Optional) In **Authenticator**, choose the authenticator name (default is `snowflake`).

   > **Tip**: Use `externalbrowser` for SSO-based login.

5. Click the **Test Connection** button to verify your settings.

### SSO authentication

**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

To connect using Snowflake SSO:

1. In the **Authentication** list, select **SSO (Browser)**.
2. Enter your Snowflake **Username**.
3. (Optional) Enter a **Role** if you use RBAC.
4. Click the **Test Connection** button to verify your settings.

### Private key authentication

**Note**: This feature is available in [Lite](Lite-Edition), [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

To connect using a private key:

1. In the **Authentication** list, select **Private key**.
2. Enter your Snowflake **Username**.
3. Upload your **Private key** file or paste the key.
4. Enter the **Key password** for your private key.
5. (Optional) Enter a **Role** if you use RBAC.
6. Click the **Test Connection** button to verify your settings.