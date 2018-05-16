# NanoAccess
Provides limited access to the SDK components.

Implementation of NanoAccess is provided to the App, from conversation creation.
The NanoAccess enable App to handle Live agent handover, create conversation, post requests, etc. 
```kotlin
NanoAccess nanoAccess = NanoRep.initializeConversation(account, ...)

interface NanoAccess {

    fun sendHandover(text:String)

    fun endHandover()

    fun postStatement(statement:StatementRequest, 
                      onStatementResponse: OnStatementResponse?) 
                                        : StatementPostStatus

    fun postRequest(query:String, 
                    onStatementResponse: OnStatementResponse?) 
                                        : StatementPostStatus

    fun createConversation(account: NRAccount)

    fun setConversationListener(listener:ConversationListener?)
}
```  

## InternalNanoAccess              
Provides extended access to the SDK components.
This is an internal SDK access and it is not provided to the App. 
Enable access to the conversation configurations, account params, engine functionality,etc.