
# Listeners
## ErrorListener
Provides the ability to listens to SDK error notifications and react as needed.
```kotlin
interface ErrorListener{
    fun onError(error: NRError){}
}
```
NRError contains the following: code, reason, message and data object.
The last may contain whatever value that needed for handling the error, or some extra details regarding the error.

#### Example: Statement error
> failed request is considered statement error has the following values:   
    code = NRError.StatementError   
    reason = NRError.ConversationNotFound or NRError.ConnectionException   
    data = StatementRequest (the failed request object)

[<sub>view sample implementation</sub>](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/blob/master/ConversationDemo/app/src/main/java/com/conversation/demo/MainActivity.java#L513)  

*This listener is the base for the following listeners.*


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
[<sub>view sample implementation</sub>](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/blob/master/ConversationDemo/app/src/main/java/com/conversation/demo/MainActivity.java#L357)   


This listener is passed to the SDK on conversation initialization.
```java
NanoRep.initializeConversation(nrAccount, conversationStateListenerImpl);
```

## ConversationEventListener

Listener to chat UI events and actions that needs apps further handling.
```kotlin
interface ChatEventListener : ErrorListener {

    // phone call was requested
    fun onPhoneNumberNavigation(phoneNumber: String)

    // Url link was selected: returns true if was handled
    fun onUrlNavigation(url: String): Boolean  

    // Chat ui is loaded and ready for interactions.
    fun onChatLoaded()

}
```
[<sub>view sample implementation</sub>](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/blob/master/ConversationDemo/app/src/main/java/com/conversation/demo/MainActivity.java#L600)
   
