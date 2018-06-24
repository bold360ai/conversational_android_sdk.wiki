# SDK listeners

## ErrorListener
Provides the ability to listens to SDK error notifications and react as needed.
>Usage example: Collection of failed requests while offline and try to re-post them after re-connection.   

```kotlin
interface ErrorListener{
    fun onError(error: NRError){}
}
```
NRError object contains: code, reason, message and may contain an extra data, if needed, for error handling.
>for example: failed statement error can have the following values:   
    code = NRError.StatementError   
    reason = NRError.ConversationNotFound or NRError.ConnectionException   
    data = StatementRequest (the failed request object)

This listener is the base for the following listeners.   


## ConversationStateListener
A tool to enable app to "listens" to conversation status changes and action requests.  
```java
public interface ConversationStateListener extends ErrorListener {
    // indicates that conversation was created. requests passed to the SDK should contain the new id.
    void onConversationIdUpdated(String conversationId);

    // on termination, enables app to release sources
    void onConversationTermination(Conversation conversation);

    // a request to provide missing data for the bot get a contexted response.
    void onMissingEntities(StatementResponse response, NRConversationEngine.MissingEntitiesHandler handler);

    // a request to provide personal info that will be used in the response display 
    void handlePersonalInformation(String methodName, NRPrivateInfo privateInfo);

    // indicates that live session was requested. 
    void onInitializeChatHandover();

    // passes request from the user to the live agent
    void onChatHandoverInput(StatementRequest statementRequest);

}
```

An implementation is passed to the SDK on conversation initialization.
```java
NanoRep.initializeConversation(nrAccount, conversationStateListenerImpl);
```


>_Tip:_ Conversation fragment can be created on the `onConversationIdUpdated` event, which indicates that the conversation session was created and ready.
  [_**make sure to open the fragment only once.**_]

## ConversationEventListener

Listener to chat UI events.
```kotlin
interface ChatEventListener : ErrorListener {

    fun onPhoneNumberNavigation(phoneNumber: String)

    fun onUrlNavigation(url: String): Boolean  // returns true if link could be activated

    fun onInAppNavigation(navTo: String)

    fun onChatLoaded()

}
```
>**Notice, `onChatLoaded` is fired when the conversation UI was fully loaded and is ready to receive inputs.   
Once loaded, app can inject requests/responses to the chat screen.**   
Injections that will be done prior to this event will fail.

   