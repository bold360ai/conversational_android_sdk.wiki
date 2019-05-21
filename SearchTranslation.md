# Translation

In order to translate texts at the Search SDK, the `String.xml` resource file can be overriden by the app.

The overridable keys are:

- "app_name"
- "surveyTitle"
- "actionPrompt"
- "ok"
- "yes"
- "no"
- "clear"
- "noResultsTitle"
- "pleaseSelect"
- "chooseFile"
- "contextDialogTitle"
- "confirmationDialogButton"
- "feedbackConfirmationDialogBody"
- "confirmationDialogTitle"

*`Example:`*

>The next `String.xml` resource file is located at the app's res/values directory

```xml
<resources>

    <string name="app_name">BoldApp</string>
    <string name="surveyTitle">Was this article helpful?</string>
    <string name="actionPrompt">What\'s wrong with this answer?</string>
    <string name="ok">Ok</string>
    <string name="yes">YES</string>
    <string name="no">NO</string>
    <string name="clear">Clear</string>
    <string name="noResultsTitle">No Results</string>
    <string name="pleaseSelect">Choose the issue</string>
    <string name="chooseFile">Select a file</string>
    <string name="contextDialogTitle">Multiple answers are available. Choose context:</string>
    <string name="confirmationDialogButton">Ok</string>
    <string name="feedbackConfirmationDialogBody">Thank you for your feedback.</string>
    <string name="confirmationDialogTitle">Successfully Sent</string>
</resources>
```

For farther information about translation at Android follow the next link: [Support different languages and cultures](https://developer.android.com/training/basics/supporting-devices/languages.html)