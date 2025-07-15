<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Show the suggestion](#show-the-suggestion)
<!-- END doctoc -->

AI query suggestion helps you finish entire SQL statements based on what you’ve started typing. It works inside
the [SQL Editor](SQL-Editor) and shows suggestions as ghost text.

### Show the suggestion

To use the **AI query suggestion**:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistant.
2. Enable AI query suggestion in the [SQL Competition](AI-Assistance-settings#sql-completion) preferences.
3. Start writing a query in the SQL Editor.
4. Add a comment above the query to guide the AI.

    ```sql
    -- find flight with flight_id equal or less then 1230
    SELECT  
    ```
    
    > **Note**: You need to place your cursor where you want the query to appear.

5. Right-click anywhere in the **Script panel** to open the context menu, then select **AI commands -> Show AI Suggestion Text**.
   Or use the shortcut:

    - <kbd>⌥+⌘+→</kbd> (macOS).
    - <kbd>Alt+Ctrl+→</kbd> (Windows).

      ![](images/ai/ai-query-suggestion.png)

6. Do one of the following:

    - Press <kbd>→</kbd>, <kbd>Tab</kbd>, or <kbd>Enter</kbd> to insert the suggestion.
    - Press <kbd>Esc</kbd> to dismiss it.

> **Tip**: To change the background and foreground colors of the suggestion hint, navigate to **Window -> Preferences -> 
> User Interface -> Appearance -> Colors and Fonts**.