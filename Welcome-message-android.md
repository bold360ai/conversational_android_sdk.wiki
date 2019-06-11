# Welcome message
### How to configure:
<img alt='Define "on load" article in console' src='images/welcome_article_console.png' width=90%/>

Once configured, article id will be accessible on  cnf response under `onloadQuestionId` property.   
If configured, the welcome article will be displayed on chat start as the first element in the chat. Quick options and channeling if this article will be accessible until first user query.   
Welcome article can be configured along side FAQs. Both elements will be displayed on chat start.

<img alt='welcome article followed buy FAQs' src='images/welcome_faqs.png' width=50%/>

### How to customize:
ConversationSettings supports changing the welcome message.
On the conversationSettings object passed on chat creation, set the welcome message article id if needed.
```java
 ConversationSettings settings = new ConversationSettings()
                                    .setWelcomeMessage(welcomeMessageId);
```

- If welcome article id was not changed, console configuration will apply (if configured)
- To disable the welcome message set welcome article id set to `null`.
- If welcome article id was set to a valid/existing article, the article will be displayed as welcome message.
- If welcome article id was set to an invalid/non-existing article, no welcome message will be displayed. Error message will be added to the logcat.   
<font color="#ff0000">"E/NRConversationEngine: failed retrieving welcome message: errorCode: [client_error], reason: [Bad Request], description: [Missing statement or postback parameter]"</font>
 
> **Notice**, Welcome message is retreived <U>once per chat</U>. If the current chat is continuance chat, the welcome message won't be retreived again. 