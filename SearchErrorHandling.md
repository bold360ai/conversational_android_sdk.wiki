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

Error Codes:
At the search SDK there are the following:
```java
@IntDef({NRErrorCodes.CONNECTION, NRErrorCodes.SESSION, NRErrorCodes.RESPONSE, NRErrorCodes.FETCH_DATA, NRErrorCodes.FEEDBACK, NRErrorCodes.CHANNEL, NRErrorCodes.ARTICLE, NRErrorCodes.FORM})
public @interface NRErrorCodes {
    int CONNECTION = 1;
    int SESSION = 2;
    int RESPONSE = 3;
    int FETCH_DATA = 4;
    int FEEDBACK = 5;
    int CHANNEL = 6;
    int ARTICLE = 7;
    int FORM = 8;
}
```