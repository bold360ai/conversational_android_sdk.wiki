# Error handling

While chat takes place, errors can be raised by every component of the Search SDK.  
Communication errors, requests errors, search errors, etc.
Errors are passed to the _**`app`**_ through the WidgetListener implementation.

``` java
public interface Nanorep.NanoRepWidgetListener {
    ...
    void onError(@NotNull NRError error);
    ...
}
```

Errors are represented by **NRError** class.   
The cause for the error and the relevant action activation, can be established by checking the errorCode and the errorReason. 

``` java
public static NRError error(String domain, int code, String description) {
        NRError error = new NRError();
        error.setDomain(domain);
        error.setCode(code);
        error.setDescription(description);
        return error;
    }
```

Error Codes available at the Search SDK:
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
    int noSuggestions = 1002;
    int noSuggestionsInCache = 1003;
}
```