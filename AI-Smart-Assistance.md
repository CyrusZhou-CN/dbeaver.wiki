<!-- frontmatter client=Desktop search.boost=3 -->
<!-- META products: [CE, LE, EE, UE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [AI assistant setup](#ai-assistant-setup)
- [AI assistant features](#ai-assistant-features)
  - [Create and edit queries](#create-and-edit-queries)
  - [Understand and troubleshoot queries](#understand-and-troubleshoot-queries)
  - [Assist data transfer](#assist-data-transfer)
  - [Get insights about database objects](#get-insights-about-database-objects)
- [Data privacy](#data-privacy)
- [Disable AI assistance](#disable-ai-assistance)
<!-- END doctoc -->


DBeaver provides **AI Chat** for working with databases in natural language. You can ask questions, create
and edit queries, troubleshoot errors, or explore database objects. This capability is powered by integrations with the
following AI services:

- **OpenAI** ([GPT language model](https://platform.openai.com/docs/models/))
- **GitHub Copilot** ([Copilot](https://github.com/features/copilot))
- **Azure OpenAI** ([Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service)) ![](images/commercial.png)
- **Google Gemini** ([Gemini](https://gemini.google.com/)) ![](images/commercial.png)
- **Ollama** ([Ollama](https://ollama.com/)) ![](images/commercial.png)

DBeaver is not affiliated with OpenAI, Microsoft Azure, Google, Ollama or GitHub Copilot. Integration with AI
assistance is achieved through the public APIs. To use AI assistance, register with the respective service provider and
[get a secret key](AI-Assistance-settings#basic-setup).

> **Important**: Some paid AI provider plans don’t allow access for use in third-party applications. Make sure your
> subscription includes this capability before connecting.

## AI assistant setup

To activate the AI assistance in DBeaver, configure the API token:

1. Navigate to **Window -> Preferences -> General -> AI**.

2. Ensure the **Enable AI integration** option is activated.

3. In the **API token** field, input your AI secret key.

4. Save the changes.

    ![](images/ai/ai-token-settings.png)

     > For more info on configuration settings, see [AI assistant settings](AI-Assistance-settings).

## AI assistant features

### Create and edit queries

- [**AI Chat**](AI-chat). ![](images/commercial.png) Chat naturally with AI to ask questions and get queries.
- [**AI command**](AI-command). Run AI command directly in the SQL Editor. Type command like  
  `@ai show films in which Grace Mostel starred`, and let AI generate the SQL for you.
- [**AI query suggestion**](AI-query-suggestion). ![](images/commercial.png) See SQL suggestions as you type in the SQL Editor.
- [**AI speech recognition**](AI-speech-recognition). ![](images/commercial.png) Convert spoken input into text and use it to generate SQL queries.
- [**AI smart completion**](AI-smart-completion). Type plain-language queries, and let AI convert them into SQL.

### Understand and troubleshoot queries

- [**AI query explanation**](AI-query-explanation). ![](images/commercial.png) Run AI to explain what a query does in plain
  language.
- [**AI error explanation**](AI-error-explanation). ![](images/commercial.png) Click **Explain and Fix** to see what went
  wrong and how to fix a failed query.

### Assist data transfer

- [**Map with AI**](Data-migration#mapping-rules). ![](images/commercial.png) Automatically map source tables and columns to
  target names and types. AI analyzes sample data and schema structure, then suggests mappings.

### Get insights about database objects

- [**Describe object with AI**](AI-smart-metadata-description). ![](images/commercial.png) Let AI describe the purpose
  of a table, view, or other object.

> **Best practices for prompt formulation**:
> 
> - **Language**: While AI supports multiple languages, it's recommended to use English for best results.
> - **Database knowledge**: Familiarity with your database structure enhances the accuracy of generated queries.
> - **Iterative refinement**: Start with a general request and refine iteratively. As you provide more specific details, the AI's output will become more relevant.
> - **Explicit details**: If you know certain tables or columns that should be part of the query, include them in your request for better accuracy.

## Data privacy

We prioritize data safety and user privacy. In this section, we outline how data is managed and the measures taken to
protect user privacy when using the AI assistance.

To enable the AI assistance capabilities, table and column names from the current database schema are transmitted
to AI provider. This step is crucial for accurately translating user requests into SQL queries. Key considerations regarding
data privacy are as follows:

- **Data sharing options**: By default, only table and column names are sent to AI provider. You can optionally allow
  sharing [sample data](AI-Assistance-settings#sample-data) or
  include [additional structure details](AI-Assistance-settings#send-database-structure).

- **User Consent**: On the first use of AI completion for a specific connection, DBeaver will prompt for your
  confirmation to send metadata. This confirmation is mandatory to use the feature.

   ![](images/ai/ai_smart_assistance_9.png)

- **Log Transparency**: The entire request can be logged for your review. To enable this, navigate to **Preferences**
  and check the **Write GPT queries to debug log** option.
- **Selective Metadata Sharing**: If you prefer not to share information about certain tables, adjust the tables in
  scope using the **Scope** field.
- **Azure OpenAI privacy**: If you use Azure OpenAI, be aware that it operates under its
  own [privacy policy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy). It's recommended
  to review their terms before using. ![](images/commercial.png)
- **Google Gemini privacy**: When utilizing Google Gemini, it is important to understand the specific
  data [privacy measures](https://www.gemini.com/legal/privacy-policy). ![](images/commercial.png)

## Disable AI assistance  

Learn more about [disabling AI assistance](Disable-AI-assistance).