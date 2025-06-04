<!-- frontmatter client=Desktop -->
<!-- META products: [CE, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Define the scope](#define-the-scope)
- [History](#history)
<!-- END doctoc -->



> **Note**: This feature is available in the Community edition only. If you're using Lite, Enterprise, or Ultimate editions, use [AI chat](AI-chat) instead.

To interact with databases using the **AI Smart completion**:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistance.
2. Launch the **SQL Editor**.
3. Click on the **AI smart completion** icon ![](images/ai/ai-smart-completion-button.png) located in the left toolbar
   of the **SQL Editor**.

    > **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

4. Input your natural language request in the **AI smart completion** window.
5. Click **Translate** to get the SQL query.

    ![](images/ai/ai_smart_assistance_2.png)

### Define the scope

To enhance the precision of AI-assisted SQL queries, especially in extensive database schemas, setting the scope is key.
This action narrows down the AI's focus, ensuring it generates more relevant queries.

1. In the **AI Smart completion** interface, navigate to the **Scope** field.

    ![](images/ai/ai_smart_assistance_3.png)

2. You can choose from:
    - **Current Schema**: Focuses the AI on the schema you are currently using.
    - **Current Database**: Limits the AI to the database currently selected.
    - **Connection**: Sets the AI to consider all schemas within the current database connection.
    - **Custom**: Allows you to define a more specific scope, such as a particular table or schema.

### History

The **History** field allows you to review previous requests.
