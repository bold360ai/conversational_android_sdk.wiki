
# History handling

History management is currently not provided by the SDK, but SDK supports history managing services supplied by `HistoryProvider` interface implementation.   
History service enables the following operations: add, remove, update and fetch of chat elements.     
```kotlin
interface HistoryProvider{
    fun fetch(from: Int, @FetchDirection direction: Int, listener: HistoryListener?)
    fun store(item: StorableChatElement)
    fun remove(timestampId: Long)
    fun update(timestampId: Long, newTimestamp: Long, @StatementStatus status: Int)
}
```
To enable history support, `HistoryProvider` implementation should be injected by the `ChatServicesInjector` provided on NRConversationFragment creation. 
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
### History Fetching
First history fetch is done when the chat screen is loaded. Chat screen is scrolled to the bottom of the newest element.   
History fetching can be paged. Page size defined by the app.   
History is fetched as long as user scrolls the chat up to older elements and as long as the history list provided on fetch is not empty.    

### History storing
Newly added chat elements will be passed for storage using the HistoryProvider.     
`historyProvider.store(StorableChatElement)`

### History update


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


















