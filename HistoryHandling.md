
# History handling

History management is currently not provided by the SDK, but SDK has history handling support.   
History service enables the following operations: add, remove, update and fetch. SDK uses a `HistoryProvider` implementation for this actions.  
```kotlin
interface HistoryProvider{
    fun fetch(from: Int, @FetchDirection direction: Int, listener: HistoryListener?)
    fun store(item: StorableChatElement)
    fun remove(timestampId: Long)
    fun update(timestampId: Long, newTimestamp: Long, @StatementStatus status: Int)
}
```
To enable history support, pass a HistoryProvider implementation, on ConversationFragment creation.
```java
NRConversationFragment.newInstance(new ChatServicesInjector() {

                    @Override
                    public HistoryProvider getHistoryProvider() {
                        return historyProviderImpl;
                    }

                    @Override
                    public ConversationViewsProvider getUiProvider() {
                        return uiProvider;
                    }

                }, chatEventListener)
        );
```

History pages fetching are configured on the using app. SDK loads history until empty list as long as user keeps scrolling for more.   
SDK ask for history block starting from a certain index, page size is defined on app.   
If supported, newly added chat elements will also be passed for history storage.     

> History "items" are defined by `StorableChatElement` interface.   
```kotlin
interface StorableChatElement {

    // byte array representation of the element should be kept as is.
    fun getStorageKey():ByteArray

    @ChatElement.Companion.ChatElementType fun getType() : Int

    fun getTimestamp() : Long

    @StatementStatus fun getStatus() : Int = StatusPending 
}
```


















