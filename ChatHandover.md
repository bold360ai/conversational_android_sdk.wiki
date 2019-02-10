
# Chat Handover   
Giving the app control of the requests responses. Usually is used for app's Live agent supplier connection.   

## Overview

### Simple Flow
![Sequence Diagram](diagrams/handover-sd.png)

<details>
<summary>UML internal code</summary>

@startuml

Actor User
participant Chat
participant SDK
participant App

Actor Agent

User -> Chat: select "chat" channel
Chat -> SDK: start Handover session
SDK --> App: onInitializeChatHandover()\nHandover session started
...
App -> Chat: injectResponse("waiting for agent..",\nStatementScope.SystemScope())
App -> Chat: injectResponse("Hello, how can i help?",\nStatementScope.HandoverScope)
...
Loop Chatting with Agent
|||
User --> Chat: typing request to agent
Chat -> SDK: postRequest(StatementRequest)
SDK --> App: onChatHandoverInput()\nrequest to agent
App --> Agent: handle request
activate Agent
Agent --> App: response
deactivate Agent
App -> Chat: injectResponse("response from agent...",\nStatementScope.HandoverScope)
|||
end Loop
...
App --> SDK: endHandover()\nending session
@enduml

</details>

## Usage

### _Activating Handover_
Handover activation is done by selecting the "chat" channel on response quick options.

<img alt='Handover channel' src='images/handover-channel.png' width=50%/>     

>   
Once Handover was initialized, the app will be notified with `ConversationListener.onInitializedChatHandover()` event, that Handover state is ready.   
At this point the app can inject statements to the chat as Live agent or as System.
Statements can also be in HTML format.

<a id="messages-injection"></a>  
#### <U>Injection of system messages:</U>
Messages should be of type String and can contain simple strings or complicated HTML format strings.   

```java
conversationFragment.injectResponse("Starting live chat please wait for agent to connect...", 
                                    StatementScope.SystemScope()); 

//or in case the handover is not possible due to connection problems:

conversationFragment.injectResponse("Failed to initiate live chat, please check your internet connection",  
                                    StatementScope.SystemScope());
```

#### <U>Injection of agent messages:</U>
```java
conversationFragment.injectResponse("Hey, my name is Bob, how can I help?", 
                                    StatementScope.HandoverScope()); 
```

### _Chatting via Handover_
Requests to the handover are passed straight to the app using the `ConversationListener.onChatHandoverInput(StatementRequest statementRequest)` method.   
The `statementRequest` object contains the same data as regular `Bot` request.   
To get the request text use `statementRequest.getText()`.

__*App should notify the SDK regarding `Handover request` status.*__   
That can be done by using the request provided callback.   

 - If request failed, like in case the request couldn't be delivered to a live agent, use the `callback.onError` to pass error indication to the SDK.
    ```java 
    OnStatementResponse callback = statementRequest.getCallback();
    if(callback != null) {
        callback.onError(new NRError(NRError.LiveStatementError, 
                                     NRError.ConnectionException, 
                                     statementRequest));
    }
    ```

- If request successfully passed to a live agent, and a response is ready to be delivered, use `callback.onResponse` to pass the response to the SDK. 
    ```java
    OnStatementResponse callback = statementRequest.getCallback();
    if(callback != null){
        callback.onResponse(new StatementResponse(responseText, statementRequest));
    }
    ```

### _Ending Handover Session_
At any time the app can end the `Handover session` using the `nanoAccess.endHandover()`.    
Ending Handover chat can be triggered by user predefined request format, or by agent (app).

### _Error Handling_
`Handover requests` can be collected in case of failure, as with regular requests, and be re-posted, when handover service is available.    
The re-posting of failed `Handover requests` is done by the app. Once a success response is available, the response should be passed to the SDK via the request provided callback.
```java
//for example:
private void postFailedStatements() {

    for(FailedStatementRequest request : failedStatements){
        if(!connectionOk) break; // no point of trying to re-send

        if(request.isLive){
            onChatHandoverInput(request); // as if was activated from the SDK on first request call

        } else {
            ...
        }

        failedStatements.remove(request);
    }
}

public void onChatHandoverInput(@NonNull StatementRequest statementRequest) {
    // handling Handover request......
    ...

    // Once response is ready:
    OnStatementResponse callback = statementRequest.getCallback();
    callback.onResponse(new StatementResponse(responseText, statementRequest));
    
    ...
}
```

### _File Upload_
While in handover process, there is a support for uploadFile.
When the session starts the file upload icon is being shown.

<img alt='Handover channel' src='images/handover-fileUpload.png' width=50%/>   

The user's click event is being passed to the app by the next `ChatEventListener` method:
 
 ```java
 @Override
public void onFileUploadClicked() {
    Toast.makeText(getContext(), "Handle file upload event",Toast.LENGTH_SHORT).show();
}
```

#### Upload view customization

In order to change the file upload icon, override the next method from the `ConversationViewsProvider` interface:

```java
@Override
public Drawable getFileUploadImage(Context context) {
    return getContext().getResources().getDrawable(R.drawable.ib_attach);
}
```

> Note: If no image should be displayed, one should override this method and return `null`.

### _Agent Typing event_

In order to control the agent typing view, one should use the next `NanoAccess` method:

```java
fun updateTypingState(isAgentTyping: Boolean)
```

>Usage example:

```java
// Agent Typing simulation
private void agentResponseSimulation(final boolean typingIndication) {

        // Present typing indication
        if (typingIndication) {
            nanoAccess.updateTypingState(true);
        }

        if (conversationFragment != null && conversationFragment.get() != null) {
            View view = conversationFragment.get().getView();

            if (view != null) {
                view.postDelayed(new Runnable() {
                    @Override
                    public void run() {
                        if (conversationFragment.get() != null) {
                            conversationFragment.get().injectResponse("Hey, my name is Bob, how can I help?",
                                    StatementScope.HandoverScope());

                            // Hide typing indication
                            if (typingIndication) {
                                nanoAccess.updateTypingState(false);
                            }
                        }
                    }
                }, 3000);
            }
        }
    }
```

#### Agent typing view customization

The `AgentTypingView` extands a class called `AgentTypingSettingsProvider`, Which includes the following setters:

- `setMargins(top :Int?, left: Int?, right: Int?, bottom: Int?)` - in order to set the margins of the view, the parameters are Nullable.
- `setCompoundText(String compound text)` - sets the compound text (in addition to the drawable)
- `setCompoundDrawableRes(Drawable compoundDrawableRes)` - where
`compoundDrawableRes` can be a vector drawable which will be animated at the view.

> Note: If no drawable should be displayed, one should override this method and return `null`.

In order to customize the `AgentTypingView`, override the next method from the `ConversationViewsProvider` interface:

```java
  @Override
        public AgentTypingSettingsProvider getAgentTypingSettingsProvider() {
            AgentTypingSettingsProvider agentTypingSettingsProvider = new AgentTypingSettingsProvider();
            agentTypingSettingsProvider.setCompoundText("Agent is typing");
            agentTypingSettingsProvider.setCompoundDrawableRes(R.drawable.agent_typing_vector_drawable);
            return agentTypingSettingsProvider;
        }
```

## Basic Sample
> **_Follow instruction in the following link: [ConversationDemo](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/ConversationDemo) sample_**