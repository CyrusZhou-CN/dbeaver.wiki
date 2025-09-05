<!-- frontmatter client=Desktop -->
<!-- META products: [LE, EE, UE, TE] -->
> **Note**: This feature is available in [Lite](Lite-Edition.md), [Enterprise](Enterprise-Edition.md), [Ultimate](Ultimate-Edition.md) and [Team](https://dbeaver.com/docs/team-edition/) editions only.
<!-- START doctoc -->
#### Table of contents
- [Using AI speech recognition](#using-ai-speech-recognition)
  - [AI speech recognition settings](#ai-speech-recognition-settings)
<!-- END doctoc -->

DBeaver provides speech recognition in AI Chat. This feature lets you convert spoken input into text, which
can then be used to generate SQL queries or ask questions about your databases.

## Using AI speech recognition

To use the **AI speech recognition**:

1. [Activate](AI-Smart-Assistance#ai-assistant-setup) the AI assistant.
2. Click on the **AI Chat** icon ![](images/ai/ai-smart-completion-button.png) located in the DBeaver [toolbar](Application-Window-Overview#toolbar).

    - Alternatively, open the **SQL Editor** and click on the **AI assistant** icon ![](images/ai/ai-smart-completion-button.png) located in the left toolbar
    of the [SQL Editor](SQL-Editor).

    > **Note**: The toolbar is customizable. For further information, refer to [Toolbar Customization](Toolbar-Customization) article.

3. In the chat window, click the Microphone button (![](images/ai/ai-speech-recognition-button.png)) to start speech
   recognition, speak your request, and wait for it to be transcribed into text. You can edit the text before sending
   it.
4. Press the **Send** button to get the SQL translation, then choose one of the following options:

    - **Execute** to run the generated SQL query
    - **Editor** to open the query in the SQL Editor and continue working with it directly
    - **Copy** to copy the query to your clipboard and paste it wherever you need

    ![](images/ai/ai-chat-demo.png)

### AI speech recognition settings

You can fine-tune how speech recognition works in **AI Chat**.
Go to **Window -> Preferences -> General -> AI**.

| Setting                   | Description                                               |
|---------------------------|------------------------------------------------------------|
| **Transcript model**      | Selects the AI model used for converting speech to text    |
| **Language**              | Sets the language for recognition and responses            |

> **Tip**: For the full list of AI settings, see [AI configuration](AI-Assistance-settings).