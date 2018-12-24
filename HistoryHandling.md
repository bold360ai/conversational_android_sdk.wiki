
# Conversation History service

### Supported history operations include the following:
- **Fetch** - Fetches previously stored conversation history.
- **Remove** - Remove stored elements from history. (by timestamoId)
- **Store** - Store new elements in history.
- **Update** - Update elements that were stored in history. (by timestampId)

History management is currently not provided by the SDK.   
In order to add history support to the chat, application should provide an implementation of `HistoryProvider` interface. 

``` java
// Implement the following:
public interface HistoryProvider {
    void fetch(int from, boolean older, HistoryListener listener);

    void store(StorableChatElement element);

    void remove(long timestampId);

    void update(long timestampId, StorableChatElement element);
}

// Pass implementation to the Chat SDK:
NRConversationFragment.newInstance(new ChatServicesInjector() {

            @Override
            public HistoryProvider getHistoryProvider() {
                return HistoryProviderImpl;
            }

            @Override
            public ConversationViewsProvider getUiProvider() {
                return ConversationViewsProviderEx;
            }

        }, ChatEventListenerImpl)
);
```
## What is stored in history?
Elements that should be stored in history implements the `StorableChatElement` interface.
**_Notice_** - Storable element contains a `storageKey`, this key should NOT be changed nor deleted, otherwise
history will not be fetched properly. 




























