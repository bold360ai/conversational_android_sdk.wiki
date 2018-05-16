
# Chat Engagement

The SDK supplies a number of tools for the __**`app`**__ to engage and manipulate conversation flow.
Statements can be injected to the chat with or without chat element indication, and as various response sources.

### Query Posting
<a id="nanoPost"></a>
* **Using [NanoAccess](ErrorHandling#nanoAccess)**, queries can be posted to the BE, without visual chat indication. On the response callback the __**`app`**__ can decide if the response should or not be displayed over the chat screen.   

    ``` kotlin
    fun postRequest(query:String, onStatementResponse: OnStatementResponse?) : Long 

    exp:
    nanoAccess.postRequest("Skin care", object: OnStatementResponse{
        
        override fun onResponse(response: StatementResponse) {
            ...
            // if chat element display is needed:
            conversationFragmentInstance.onResponse(response)
        }

        override fun onError(error: NRError) {
            // error handling  done here
            ...
        }
    })
    ```    

    The StatementRequest object will be available on the response callback, if succeeded. `response.getStatementRequest()`   

* **Using ConversationFragment**, to post queries to the BE, with chat element display on screen, as if user manually typed some text on the input component. Response will be handled by the conversationFragment.
    ``` java
    conversationFragmentInstance.injectRequest(query:String)
    ``` 
___


### Statement Posting
Posting a StatementRequest object strait to engine handling, without creating the ui display.
This method is useful for re-posting of failed statements. Since their visual display was already done on the first post, there is no need to reinsert them to the chat screen.

``` java
nanoAccess.postStatement(statementRequest, onStatementResponseCallback)

```
- __statementRequest -__ The request to post.
- __onStatementResponse -__ The callback implementation, for handling the response. Here the __**`app`**__ can provide a different response handling, or use the ConversationFragment provided handling, by calling, `conversationFragmentInstance.onResponse(statementResponse)`. [more...](#nanoPost)
 
 ___