
# Connectivity Changes

Connectivity changes may influance the regular conversation creation flow.

### __Online conversation creation flow:__   
NanoRep initialized and __**`app`**__ recieves, 'onConversationIdUpdated' event, with the newely created conversation Id.   
now the ConversationFragment can be created.
If on some point device lost connectivity, posted queries will raise errors with `errorCode = NRError.StatementError` and `reason = NRError.ConnectionException`.    
Once device regained connectivity, the __**`app`**__ don't need to activate conversation creation, it only needs to post failed statements. failed statement conversationId, should not be changed in this scenario.

### __Offline conversation creation flow:__
If the device is offline, the conversation won't be created. __**`app`**__ will be notified with an error. Error will have, `errorCode = NRError.ConversationCreationError`.
in this scenario, __**`app`**__ can decide if it still needs to open the ConversationFragment. usually if History is supported. User can than see previous conversation elements and try to post new one.   
While offline posted queries, will raise errors with `errorCode = NRError.StatementError` and `reason = NRError.ConversationNotFound`.   

Failed statements can be collected by the __**`app`**__, the StatementRequest object is available on
the error object data, `NRError.getData()`. StatementRequest-s objects, can later be posted with `NanoAccess.postStatement`.

Once device regained connectivity, if conversation was not yet created, it is up to the __**`app`**__
to activate the conversation creation, using `NanoAccess.createConversation(account)` method.
When conversation is created and `onConversationIdUpdated` event is raised, __**`app`**__ can than post the collected failed statements.   

__*Notice, once conversation is created after offline mode, the re-posted failed statements should be
updated with the new conversation Id.*__   
```java
public void onConversationIdUpdated(String conversationId) {
    ...
    if(pendingConversationCreation){
        pendingConversationCreation = false;
        ...
        postFailedStatements();
    }
    ...
}

public void connectionChanged(boolean isConnected) {
    this.connectionOk = isConnected;
    if(isConnected){
        ...
        // post pending statements until disconnection
        postFailedStatements();
    }
} 

private void postFailedStatements() {
    for(StatementRequest request : failedStatements){
        if(!connectionOk) break;

        //!! a MUST, otherwise requests will be sent with previous or 0 id and will fail
        request.conversationId(conversationId);

        nanoAccess.postStatement(request, statementResponse);

        failedStatements.remove(request);
    }
}        
``` 
[<sub>_full methods..._</sub>](#fullMethod)


## Conversation screen Refreshing
__**`app`**__ should activate "refresh" on the ConversationFragment in 2 situations:   
* Once conversation was created, if ConversationFragment opened while conversation was not available.   
The refresh needed to refresh the chat elements with the retrieved configurations, and will load images and other components that vpreviously were not available.  
* Once connection was established, and conversation was already created.    
The refresh will redraw the chat elements and will load images and other components.
<a id="fullMethod"></a>
```java
public void connectionChanged(boolean isConnected) {
    this.connectionOk = isConnected;
    if(isConnected){
        if(pendingConversationCreation){
            nanoAccess.createConversation(this.account);

        } else {
            // needed to refresh previous chat items (exp: carousel images)
            if(conversationFragment != null && conversationFragment.get() != null) {
                conversationFragment.get().refresh();
            }

            // post pending statements until disconnection
            postFailedStatements();
        }
    }
}

public void onConversationIdUpdated(String conversationId) {
    this.conversationId = conversationId;
 
    if(pendingConversationCreation){
        pendingConversationCreation = false;
        // in case conversation was created, the fragment needs a refresh to update the styles
        // as defined in the configurations
        if(conversationFragment != null && conversationFragment.get() != null) {
            conversationFragment.get().refresh();
        }
        postFailedStatements();
    }
    ...
}

```  

Requests injection to the chat, while offline, will fail. The request will be added to the chat screen with pending status, a StatementError will be passed to the **`app`**. Once connection regained, the app can re-send those requests.

__*Notice: Make sure to clear failed requests collection once <u><font color=#ff0000">new Conversation</font></u> is created, in order to prevent posting requests of a different conversation while chatting on another.*__   
        
