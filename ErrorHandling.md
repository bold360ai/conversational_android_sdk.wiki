
# Error handling

While chat takes place, errors can be raised by every component of the conversation.  
Communication errors, requests errors, conversation errors, etc.
Errors are passed to the _**`app`**_ through the ConversationListener implementation.

``` java
public interface ConversationListener {
    ...
    void onError(@NotNull NRError error);
    ...
}
```

Errors are represented by **NRError** class.   
The cause for the error and the relevant action activation, can be established by checking the errorCode and the errorReason. 

``` kotlin
data class NRError @JvmOverloads constructor(
    @ErrorCode var errorCode: String = GeneralError,
    @SerializedName("error")@ErrorReason var reason:String? = null,
    var description: String?= null,
    var data: Any? = null ) 
```

ErrorCode and ErrorReason can be on of the following constant values:   
``` kotlin
    const val ConversationCreationError = "conversation_creation_error"
    const val StatementError = "statement_error"
    const val ArticleError = "article_error"
    const val FeedbackError = "feedback_error"
    const val ServerError = "server_error"
    const val ClientError = "client_error"
    const val GeneralError = "general_error"
    const val EmptyError = "empty_response_error"

    const val ConversationNotFound = "Conversation_not_found"
    const val ConnectionException = "Connection_exception"

    const val Unknown = "Unknown"


    @Retention(AnnotationRetention.SOURCE)
    @StringDef(ConversationCreationError, StatementError, ArticleError, FeedbackError,
            ConnectionException, GeneralError, EmptyError)
    annotation class ErrorCode

    @Retention(AnnotationRetention.SOURCE)
    @StringDef(ConversationNotFound, ConnectionException, Unknown)
    annotation class ErrorReason

```

## Special errors:
* #### ConversationCreationError    
    This error notifies that conversation creation failed, and that the engine don't hold a valid conversationId for requests posting.
    When the engine detects that conversationId is not valid, or missing, it tries to create the conversation, and there is no need to instruct it.   
    The only scenario when __**`app`**__ will need to initiate the conversation creation, is in case the device was offline when the NanoRep instance initialized the conversation components.   
    <a id="nanoAccess"></a>
    ``` java
    nanoAccess = NanoRep.initializeConversation(account, 
                                fetchAccountConversationData(account.getAccount()),
                                null, this, settings);                            
    ```  
       
    After the initialization, conversation creation can be instructed, by using the return value of the initialization, the __NanoAccess__ implementation.   
    
    ``` kotlin
    interface NanoAccess {
        ...

        fun createConversation(account: NRAccount)
    }
    ```

* #### StatementError
    This error notifies of statement posting failure, the reason for the error will usually be in the `NRError.reason` field.

    Failed statements can be collected by the __**`app`**__, by saving the StatementRequest object, passed on the `NRError.data` filed.

    Collected failed statements can be reposted, when the conditions, enables it.   
Post of StatementRequest, can be done with the [__NanoAccess__](#nanoAccess) interface.
    ```java
     nanoAccess.postStatement(request, statementResponse);
    ```
    > Don't forget to update failed requests with the latest `conversationId`, before posting them, to prevent 
    failures.
    ```java
    request.conversationId(conversationId)
    ```
   

* #### ConnectionException
    Usually be set as the error <u>Reason</u>. Indicates that requests failed due to network connection issue.
    > By checking the __*Reason*__ for in a StatementError, error, __**`app`**__ can decide if the statement should be reposted later when the connection is back up. as mentioned before, it is up to the __**`app`**__ to post it.    
    
    SDK provides an implementation for Connectivity status detection, that can be used by the __**`app`**__
    Creating an instance and activating its `register` method when connectivity needs to be listens and activating `unregister` method to stop listening.
    By providing a `ConnectivityListener` implementation on registering, __**`app`**__ can get connectivity status change notifications.

    ``` java
    public class ConnectivityReceiver extends BroadcastReceiver {
        
        public interface ConnectivityListener{
            void connectionChanged(boolean isConnected);
        }

        private ConnectivityListener listener;
        ...

        public void register(Context context, ConnectivityListener listener){...}

        public void unregister(Context context){...}
        ...
    }
    ```

* #### ConversationNotFound
    Usually be set as the error <u>Reason</u>. Indicates that the error caused due to an invalid or expired conversation id, provided on server requests. In this case conversation should be recreated. Conversation creation in this scenario will be detected and handled by the engine, and there is no need to force creation by the __**`app`**__.  

> NOTE: Due to an update at the connection Error handling at version 1.8.5, there is a new permission requirement, follow the [setup page](Search_Setup).
   
