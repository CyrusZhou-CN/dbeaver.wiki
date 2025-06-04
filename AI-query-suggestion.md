<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Show the suggestion](#show-the-suggestion)
<!-- END doctoc -->

AI query completion helps you finish entire SQL statements based on what you’ve started typing. It works inside the [SQL Editor](SQL-Editor) and shows suggestions as ghost text.

![](images/ai/ai-query-suggestion.png)

### Show the suggestion

To use the **AI query suggestion**:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistant.
2. Enable AI query suggestion in the [SQL Competition](AI-Assistance-settings#sql-completion) preferences.
3. Start writing a query in the SQL Editor.
4. *(Optional)* Add a comment above the query to guide the AI.

    ```sql
    -- Get the top 10 products by sales  
    SELECT  
    ```

5. Right-click anywhere in the **Script panel** to open the context menu, then select **Show AI Suggestion Text**.
   Or use the shortcut:

    - **Option+Cmd+Right Arrow** (macOS).
    - **Alt+Ctrl+Right Arrow** (Windows).

6. Press **Right Arrow** to insert the suggested text.