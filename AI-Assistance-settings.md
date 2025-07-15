<!-- frontmatter client=Desktop search.boost=2 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Basic setup](#basic-setup)
  - [OpenAI](#openai)
  - [GitHub Copilot](#github-copilot)
  - [Azure AI](#azure-ai)
  - [Google Gemini](#google-gemini)
  - [Ollama](#ollama)
- [AI integration configuration](#ai-integration-configuration)
- [AI assistant configuration](#ai-assistant-configuration)
  - [SQL Completion](#sql-completion)
  - [Send database structure](#send-database-structure)
  - [Sample data](#sample-data)
- [Install AI assistant in Community Edition](#install-ai-assistant-in-community-edition)
<!-- END doctoc -->


To use the AI assistance in DBeaver, you’ll need to complete a few setup steps. This article explains how to add
your service credentials, and adjust specific settings for your AI service.

### Basic setup

AI assistance is enabled by default. Switch the provider using the **Service** dropdown menu. Supported providers:

* **OpenAI**
* **GitHub Copilot**
* **Azure OpenAI** ![](images/commercial.png)
* **Gemini** ![](images/commercial.png)
* **Ollama** ![](images/commercial.png)

To get started, follow this guide to add your service keys and configure settings specific to the AI service you’re
using:

#### OpenAI

1. Sign up on the [OpenAI platform](https://openai.com/api/).
2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.
3. In DBeaver, go to [Engine Settings](#ai-integration-configuration) and insert this key into **API token** field.
4. Choose the model.
5. Apply the changes.

> **Note**: OpenAI services are available in specific countries. Consult the [supported countries](https://platform.openai.com/docs/supported-countries) list to verify availability in your location.

#### GitHub Copilot

1. Sign in to your [GitHub account](https://github.com/).
2. Go to the [GitHub Copilot page](https://github.com/features/copilot) and activate a free trial or subscription.
3. In DBeaver, go to [Engine Settings](#ai-integration-configuration) and select **GitHub Copilot**.
4. Click **Authorize** to get your OAuth code.
5. Click **Copy and Open** - this opens the GitHub authorization page.
6. Paste the code, confirm access, and authorize the GitHub Copilot plugin.
7. After completing the OAuth flow, the access token will be filled in automatically in DBeaver.

    > **Important**: The token is visible only once. After you save the changes, it’ll be masked for security.

8. Choose the model.
9. Apply the changes.

<!-- PRO versions: [LE, EE, UE, TE] start -->
#### Azure AI

1. Sign up on the [Azure platform](https://azure.microsoft.com/en-us/free/).
2. Navigate to the [Azure Portal](https://portal.azure.com/) and create a new AI service under the AI + Machine Learning section.
3. Generate and copy the credentials for the newly created service.
4. Insert these credentials into DBeaver's [Engine Settings](#ai-integration-configuration).
5. Apply the changes.

#### Google Gemini

1. Sign up on the [Google Cloud Platform](https://cloud.google.com/).
2. Navigate to the [Google Cloud Console](https://console.cloud.google.com/) and create a new project.
3. Enable the Gemini API for your project by searching for the Gemini API in the marketplace and clicking **Enable**.
4. Create credentials for your project by navigating to the **Credentials** page under **APIs & Services**. Choose **Create credentials** and select the appropriate type for your Gemini integration.
5. Copy the generated credentials.
6. Insert these credentials into DBeaver's [Engine Settings](#ai-integration-configuration).
7. Apply the changes.

> **Note**: Google Gemini services are subject to regional availability. Check the list of [available regions](https://ai.google.dev/available_regions) to ensure access in your area.

#### Ollama

Ensure that Ollama is already installed and running on a server. You will need the host address where Ollama is
installed to proceed.

1. Specify the host address of your Ollama server in the **Instance host** field, ensuring it follows the
   format `http://host:port`.
2. Click **Load Models**. If the host address is correct, DBeaver will display the available models from your Ollama
   server in the **Model** dropdown menu.
3. Select the model you need for your integration.
4. Apply the changes.
<!-- PRO versions: [LE, EE, UE, TE] end -->

### AI integration configuration

For configuring engine configuration, navigate to **Window -> Preferences -> General -> AI**.

![](images/ai/ai-token-settings.png)

| Setting                                   | Description                                                                                                                                                                                                |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable AI integration**                 | Displays the AI assistance in the SQL Editor.                                                                                                                                                              |
| **API token**                             | Input your secret key from the provider platform.                                                                                                                                                          |
| **Model**                                 | Choose the AI model.                                                                                                                                                                                       |
| **Refresh models**                        | Re-reads the list of all enabled models from the provider.                                                                                                                                                 |
| **Temperature**                           | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results.                                                         |
| **Write GPT/Ollama queries to debug log** | Logs your AI requests. For more details on logging, see [Log Viewer](Log-files).                                                                                                                        |
| **Endpoint**                              | Configure a custom endpoint URL for Azure OpenAPI interactions.                                                                                                                                            |
| **API version**                           | Select the version of the API you wish to use.                                                                                                                                                             |
| **Deployment**                            | Specify the deployment name chosen during model deployment.                                                                                                                                                |
| **Context size**                          | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |

> **Note**: The availability of Engine settings may vary depending on the AI provider you are using.

### AI assistant configuration

For configuring specific settings, navigate to **Window -> Preferences -> General -> AI -> Configuration**.

![](images/ai/ai-pro-settings.png)

#### SQL Completion

| Setting                                             | Description                                                                                                                                           |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Include source in query comment**                 | Shows your original request above the AI-generated query in the SQL Editor.                                                                           |
| **Format SQL query** ![](images/commercial.png)              | Adds formatting to the generated SQL. Uses database-default case.                                                                                     |
| **Table join rule** ![](images/commercial.png)               | Choose between explicit JOIN or JOIN with sub-queries.                                                                                                |
| **Execute SQL immediately**                         | Runs the translated SQL query immediately after generation.                                                                                           |
| **Send previous AI chat answers** ![](images/commercial.png) | Sends previous assistant responses to the AI provider. This can improve completion quality but increases token usage. Can be skipped if not required. |
| **Enable AI query suggestion** ![](images/commercial.png)    | Triggers smart SQL text suggestions using a shortcut. Suggestions are based on the current query and comments.                                        |

#### Send database structure

| Setting                                                        | Description                                                                                                                                                     |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Send column data type information**                          | Sends column data types (like `INT`, `VARCHAR`, etc.) to the AI provider. Improves completion quality, but consumes more tokens.                                |
| **Send object description**                                    | Sends object description to the AI provider. Improves completion, but may consume significant amount of tokens.                                                 |
| **Send foreign keys information** ![](images/commercial.png)            | Helps AI understand table relationships.                                                                                                                        |
| **Send unique and primary keys information** ![](images/commercial.png) | Sends unique and primary key metadata to the AI provider. Improves the quality of query generation, especially for joins and constraints, but uses more tokens. |

#### Sample data

> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.

You can send a few rows of real data to the AI provider. This helps the AI understand your table structure and content
better, so it can generate more accurate queries.

| Setting                                      | Description                                                                                                                                                                                                |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Send sample data**                         | Sends sample data to the AI provider. Improves completion quality, but increases token usage.                                                                                                              |
| **Sample data row count**                    | Sets how many rows to include when sending sample data. Used only if **Send sample data** is enabled.                                                                                                      |

### Install AI assistant in Community Edition

For users of the DBeaver Community, the GPT extension requires manual installation:

1. Navigate to **Help -> Install New Software**.
2. Within the installation dialog, locate the **Work with** dropdown. Choose **DBeaver AI integration** from the
   list.

    ![](images/ai/ai_smart_assistance_8.png)

3. Check the box next to **AI Support**. Click **Next** and proceed through the installation prompts.
4. A **Trust Artifacts** window will appear. Ensure you select all the artifacts listed and click on **Trust Selected**.
5. Once the installation is complete, restart DBeaver.
6. After restarting, launch the **SQL Editor**. On the left toolbar, you’ll now see the **GPT Chat** icon ![](images/ai/ai_smart_assistance_10.png).