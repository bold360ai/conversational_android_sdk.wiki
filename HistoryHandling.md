
# History handling

History management is currently not provided by the SDK, it should be implemented by the using app.
If history is required by the **`app`**, it should pass a HistoryProvider implementation, on ConversationFragment creation.
ConversationFragment creation method expect to receive an implementation of `ConversationInjector`. The Injector provides helpers classes for the Conversation functionality, among them an instance of `HistoryHandler`. `HistoryHandler` requiers a `HistoryProvider` implementation, that should be provided by the **`app`**. The historyProvider provides the actual access to history elelments. It enables fetching, add, remove and update of history items.

``` java
conversationFragment = NRConversationFragment.newInstance(new ConversationInjector() {
    ...

    @Override
    public HistoryHandler getHistoryHandler() {
        return new HistoryHandler(historyProvider, loadNewToOld:Boolean);              
    }
}));

public interface HistoryProvider {
    void fetchHistory(int from, boolean older, HistoryListener listener);

    void storeToHistory(HistoryItem item);

    void removeFromHistory(long timestampId);

    void updateHistory(long timestampId, long newTimestamp, @StatementStatus int status);

}
```
### _The following tools are provided by the HistoryHandler to manage items in history:_   
>_Remove from History:_   
`historyHandler.removeFromHistory(timestamp);`   

>_Insert into History:_  
`historyHandler.addToHistory(new HistoryItem(itemText, HistoryItemOrigin.OUTGOING, timestamp));`

>_Update History item, status or timestamp:_   
`historyHandler.updateHistory(timestamp, newTimestamp, statementStatus)`


Locally saved History can be retrieved while the device is offline. To achive that, open the Conversation fragment without waiting for a conversation to be created.
When ConversationFragment starts loading, it asks from the HistoryHandler for the available history starting from item 0.    
History direction display, defaults to from newest to oldest, and can be changed on HistoryHandler on instantiation.
On chat elements insertion, the HistoryProvider will be called to add the elements to history, history is saved synchronously, in the same order the elements are inserted to the chat. 
`HistoryHandler` provides the bridge to activate the `HistoryProvider'. It also manage the conversation of HistoryItem to a ChatElement, passed back to the ConversationFragment.n  
  

## HistoryItem
The HistoryHandler works with HistoryItem elements.
``` kotlin 
data class HistoryItem @JvmOverloads constructor(var text: String, 
                                                 var timestamp: Long,
                                                 var origin: HistoryItemOrigin,
                                                 @StatementStatus var status:Long = StatusPending,
                                                 var articleId: Long = 0,
                                                 var agent: AgentType = AgentType.None)

```
HistoryHandler uses `HistoryItem.timestamp` member as HistoryItem "Id".  
Same timestamp should be provided later if needs to be removed, or updated.    

In order to maintain the look and state of the item when it retrieved from history, `HistoryItem` has the following fields:   
>`origin`, Indicates if the item is actually a request or response.    
```java
public enum HistoryItemOrigin {
    INCOMING,
    OUTGOING
}
```     
>`status`, Indicates the item post status, ok if posted successfully or pending if failed. 
The status can be displayed over the request(outgoing) bubble.   
![agent type](images/request-status.png)

 >`agentType`, Indicates the type of response element this history item represents (live/bot). The agent type can be used to display the source of the response, for example with an icon on the responses bubbles. 
 ![agent type](images/agent-bubble.png)

### Failed Statements, History valuable?
By default provided HistoryHandler is used to insert the posted elements to history, no matter what was the final request element status.
In case of post failure it is up to the __**`app`**__ to decide if it wants to save failed items in history.
If removal was chose, that can be done by calling `HistoryHandler.removeFromHistory` with the request timestamp as parameter.     

___Notice: If failed items are removed from history, it is up to the app to re-insert them when/if were posted again.___

---


















