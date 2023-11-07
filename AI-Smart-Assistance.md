**Note**: This feature is available in [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions only.

<!-- START doctoc -->
#### Table of contents
- [Understanding the AI integration in DBeaver](#understanding-the-ai-integration-in-dbeaver)
  - [Initial setup](#initial-setup)
  - [Data privacy](#data-privacy)
- [AI settings and customization](#ai-settings-and-customization)
  - [Basic configuration](#basic-configuration)
    - [Credentials for OpenAI](#credentials-for-openai)
    - [Credentials for Azure AI](#credentials-for-azure-ai)
  - [Preferences](#preferences)
  - [PRO version exclusive settings](#pro-version-exclusive-settings)
  - [Disabling AI features](#disabling-ai-features)
- [Writing queries for optimal AI Assistance](#writing-queries-for-optimal-ai-assistance)
  - [Setting the scope](#setting-the-scope)
  - [Query history](#query-history)
  - [Best practices for question formulation](#best-practices-for-question-formulation)
- [Installing the GPT extension](#installing-the-gpt-extension)
<!-- END doctoc -->

DBeaver offers the ability to construct SQL queries using natural language. This capability is achieved through our
integrations with both OpenAI's [GPT-3 language model](https://platform.openai.com/docs/models/gpt-3)
and [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service).

> **Note**: DBeaver is not affiliated with OpenAI. Integration is achieved through the public API.
> - To utilize this feature, register with OpenAI and [obtain a secret key](#basic-configuration).
> - Users of the DBeaver Community version need to [install the GPT extension](#installing-the-gpt-extension) to enable
    this functionality.

### Understanding the AI integration in DBeaver

DBeaver's **AI smart assistant** feature harnesses the power of advanced AI platforms to enable users to interact with
databases using natural language. By inputting a phrase or request, the system translates this into an SQL query, 
streamlining the database querying process.

When a request is made in the **AI smart assistant** window, DBeaver collaborates with AI platforms to interpret and
translate the user's natural language into the corresponding SQL format.

#### Initial setup

To use the DBeaver's AI smart assistant feature, follow the steps below:

1. **Extension Installation**: For users of the Community edition, begin
   by [installing the necessary extension](#installing-the-gpt-extension).

2. **(Optional) Access AI Preferences**:
    - Navigate to **Window** -> **Preferences** -> **General** -> **AI (GPT)**.
    - Ensure the **Enable smart assistant** option is activated. Please note that this is typically enabled by default
      in the PRO versions.

3. **API Token Configuration**:
    - Input your AI secret key into the **API token** field.
   - Save the changes. For information on obtaining the secret key, refer to the section
     on [Basic configuration](#basic-configuration).

   ![](images/ai/ai_smart_assistance_5.png)

4. **Accessing the AI Tool in SQL Editor**:
    - Launch the **SQL Editor** (Shortcut: <kbd>F3</kbd>).
    - Click on the **GPT Chat** icon located in the bottom toolbar of the **SQL Editor**. Please note that the toolbar
      is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization).

   ![](images/ai/ai_smart_assistance_6.png)

5. **Metadata Transfer**: Upon first use, you'll be prompted to confirm the transfer of certain database metadata to
   OpenAI.

6. **Using the Feature**:
    - Input your natural language request in the **AI smart assistant** window.
    - Click **Translate** to obtain the SQL query.

   For enhanced precision, especially in databases with extensive schemas, you can specify database objects in the
   **Scope** field to narrow down the context.

#### Data privacy

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI smart assistant feature.

To enable the AI smart assistant's capabilities, table and column names from the current database schema are transmitted
to OpenAI. This step is crucial for accurately translating user requests into SQL queries. Key considerations regarding
data privacy are as follows:

- **No Table Data**: Only metadata like table and column names are shared with OpenAI. Actual table data is not
  transmitted.
- **User Consent**: On the first use of AI completion for a specific connection, DBeaver will prompt for your
  confirmation to send metadata. This confirmation is mandatory to use the feature.

  ![](images/ai/ai_smart_assistance_9.png)

- **Log Transparency**: The entire request can be logged for your review. To enable this, navigate to **Preferences**
  and check the **Write GPT queries to debug log** option.
- **Selective Metadata Sharing**: If you prefer not to share information about certain tables, adjust the tables in
  scope using the **Scope** field. [Learn how to set the scope](#setting-the-scope).
- **Disabling AI**: PRO version users can [turn off the AI feature](#disabling-ai-features), while Community Edition
  users can avoid it by not installing the AI plugin.
- **Azure OpenAI privacy**: If you use Azure OpenAI, be aware that it operates under its own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended to review their terms before using.

### AI settings and customization

To utilize the AI-enhanced functionalities within DBeaver, certain configurations and setup processes are required. This
section offers a comprehensive guide on initial setup, advanced configurations for PRO users, and customization options
to tailor the AI integration according to specific preferences.

#### Basic configuration

By default, AI smart assistant is ready to use. To start, you need to specify the service credentials based on the AI
service you choose: OpenAI or Azure AI.

##### Credentials for OpenAI

1. Sign up on the [OpenAI platform](https://openai.com/api/).

2. Navigate to the [API Keys section](https://platform.openai.com/account/api-keys) and generate a new secret key.

3. Insert this key into DBeaver's **API token** setting.

##### Credentials for Azure AI

1. Sign up on the [Azure platform](https://azure.microsoft.com/en-us/free/).

2. Navigate to the [Azure Portal](https://portal.azure.com/) and create a new AI service under the AI + Machine Learning
   section.

3. Generate and copy the credentials for the newly created service.

4. Insert these credentials into DBeaver's **Engine Settings**.

#### Preferences

For specific requirements or troubleshooting, you might want to adjust some of the following settings:

- Navigate to **Window** -> **Preferences** -> **General** -> **AI (GPT)** to access these settings.

  ![](images/ai/ai_smart_assistance_5.png)

| Setting                             | Description                                                                                                                                        |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Enable smart assistant**          | Displays the **GPT Chat** icon in the SQL Editor.                                                                                                  |
| **Include source in query comment** | Shows your original request above the AI-generated query in the SQL Editor.                                                                        |
| **Execute SQL immediately**         | Runs the translated SQL query immediately after generation.                                                                                        |
| **API token**                       | Input your secret key from the OpenAI platform.                                                                                                    |
| **Model**                           | Choose the AI model (recommended: **gpt-3.5-turbo** for SQL).                                                                                      |
| **Temperature**                     | Control AI's creativity from `0.0` (more precise) to `0.9` (more diverse).</br> Note that higher temperature can lead to less predictable results. |
| **Write GPT queries to debug log**  | Logs your AI requests.                                                                                                                             |

#### PRO version exclusive settings

For users of the [Enterprise](Enterprise-Edition), [Ultimate](Ultimate-Edition) and <a href="https://dbeaver.com/dbeaver-team-edition">Team</a> editions, additional
configurations are available:

![](images/ai/ai_smart_assistance_7.png)

| Setting                                      | Description                                            |
|----------------------------------------------|--------------------------------------------------------|
| **Send foreign keys information**            | Helps AI understand table relationships.               |
| **Send unique keys and indexes information** | Assists AI in crafting complex queries.                |
| **Format SQL query**                         | Adds formatting to the generated SQL.                  |
| **Table join rule**                          | Choose between explicit JOIN or JOIN with sub-queries. |

There is also an option to switch the **Service** from OpenAI to Azure OpenAI. Azure provides a set of distinct
settings:

![](images/ai/ai_smart_assistance_11.png)

| Setting          | Description                                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Endpoint**     | Configure a custom endpoint URL for Azure OpenAPI interactions.                                                                                                                                            |
| **API version**  | Select the version of the API you wish to use.                                                                                                                                                             |
| **Deployment**   | Specify the deployment name chosen during model deployment.                                                                                                                                                |
| **Context size** | Choose the context size between `2048` and `32768`. A larger number allows the AI to use more data for better answers but may slow down response time. Choose based on your balance of accuracy and speed. |

#### Disabling AI features

To hide the **GPT Chat** icon in the SQL Editor:

- Navigate to **Window** -> **Preferences** -> **General** -> **AI (AI)**.
- Deselect **Enable smart assistant**.

For users with PRO versions wanting to permanently disable this feature:

- Use the system variable by setting `DBEAVER_AI_DISABLED` to `true`.
- Or, add `Dai.disabled=true` to the `dbeaver.ini` file.

> **Note**: Once this feature is permanently disabled in PRO versions, it cannot be re-enabled via Preferences.

### Writing queries for optimal AI Assistance

#### Setting the scope

In cases where you're working with an extensive database schema, defining the scope can enhance the accuracy of the
AI-generated queries. The **Scope** field allows you to narrow down the context in which the AI operates, ensuring the
generated SQL queries are more relevant.

To specify a particular table:

1. In the **Scope** field, select the **Custom** option.

   ![](images/ai/ai_smart_assistance_3.png)

2. Now, select a table.

   ![](images/ai/ai_smart_assistance_4.png)

This way, the AI focuses on the part of the database you're interested in.

#### Query history

You can see the request history in the **History** field. If you are using the PRO version, you can see the request
history for previous sessions.

#### Best practices for question formulation

When using AI to generate SQL queries, it's essential to provide clear and specific input. Here's how to optimize
your questions:

- **Language**: While AI supports multiple languages, it's recommended to use English for best results.
- **Database knowledge**: Familiarity with your database structure enhances the accuracy of generated queries.
- **Iterative refinement**: Start with a general request and refine iteratively. As you provide more specific details,
  the AI's output will become more relevant.
- **Explicit details**: If you know certain tables or columns that should be part of the query, include them in your
  request for better accuracy.

For instance, if you're using the [DBeaver sample SQLite database](Sample-Database), you might phrase your request
as:

Example 1: "List all customers from Italy"

Resulting SQL:

```SQL
SELECT *
FROM customers
WHERE country = 'Italy';
```

Example 2: "montre les clients de France"

```SQL
SELECT *
FROM customer
WHERE country = 'France';
```

Example 3: "show customers who purchased blues tracks, use joins"

```SQL
SELECT c.FirstName, c.LastName, t.Name, g.Name
FROM Customer c
         JOIN Invoice i ON c.CustomerId = i.CustomerId
         JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
         JOIN Track t ON il.TrackId = t.TrackId
         JOIN Genre g ON t.GenreId = g.GenreId
WHERE g.Name = 'Blues'
ORDER BY c.LastName, c.FirstName;
```

Example 4: "get names of customers who purchased blues tracks, use joins"

```SQL
SELECT DISTINCT c.FirstName, c.LastName
FROM Customer c
         JOIN Invoice i ON c.CustomerId = i.CustomerId
         JOIN InvoiceLine il ON i.InvoiceId = il.InvoiceId
         JOIN Track t ON il.TrackId = t.TrackId
         JOIN Genre g ON t.GenreId = g.GenreId
WHERE g.Name = 'Blues';
```

### Installing the GPT extension

For users of the DBeaver Community version, the GPT extension requires manual installation.

Follow these steps to install the GPT extension in the Community version:

1. Navigate to **Help** from the main menu and select **Install New Software**.

2. Within the installation dialog, locate the **Work with** dropdown. Choose **DBeaver AI (GPT) integration** from the
   list.

   ![](images/ai/ai_smart_assistance_8.png)

3. Check the box next to **AI (GPT) Support**. Click **Next** and proceed through the installation prompts.

4. A **Trust Artifacts** window will appear. Ensure you select all the artifacts listed and click on **Trust Selected**.

5. Once the installation is complete, restart DBeaver.

After restarting, launch the SQL editor. On the left toolbar, you should now see the **GPT Chat**
icon ![](images/ai/ai_smart_assistance_10.png).