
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

```xml
<img alt='Handover channel' src='images/handover-channel.png' width=50%/>
```

>
Once Handover was initialized, the app will be notified with `ConversationListener.onInitializedChatHandover()` event, that Handover state is ready.
At this point the app can inject statements to the chat as Live agent or as System.
Statements can also be in HTML format.

```xml
<a id="messages-injection"></a>  
```

#### <U>Injection of system messages:</U>

Messages should be of type String and can contain simple strings or complicated HTML format strings.

```java
conversationFragment.injectSystem("Starting live chat please wait for agent to connect...");
```

#### <U>Injection of agent messages:</U>

```java
conversationFragment.injectResponse("Hey, my name is Bob, how can I help?", StatementScope.HandoverScope());
```

### _Chatting via Handover_

Requests to the handover are passed straight to the app using the `ConversationListener.onChatHandoverInput(StatementRequest statementRequest)` method.
The `statementRequest` object contains the same data as regular `Bot` request.
To get the request text use `statementRequest.getText()`.

__*App should notify the SDK regarding `Handover request` status.*__
1. In order to update the bubble status when the agent read the message, without passing a response yet, use `nanoAccess.updateRequestStatus(request: StatementRequest, @StatementStatus status: Int)`   
`nanoAccess.updateRequestStatus(statementRequest, StatusOk);`   

2. using the request provided callback.

- If request failed, like in case the request couldn't be delivered to a live agent, use the `callback.onError` to pass error indication to the SDK.

    ```java
    OnStatementResponse callback = statementRequest.getCallback();
    if(callback != null) {
        callback.onError(new NRError(NRError.LiveStatementError, NRError.ConnectionException, statementRequest));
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

While in handover chat state, we enable support for file upload. When a handover session starts, the file upload icon will appear in the user input field area as layedout in the user input layout.   
When the upload view is clicked an event will be passed to the app via `ChatEventListener.onFileUploadClicked` for further handling. Conversational SDK does not provide an upload mechanism.

#### Upload view customization

User can override and change the file upload relevant data by overriding `ConversationViewsProvider::getFileUploadData` method. User can configure the actual View id of the upload view (in case the default layout was overrided) and the drawable that should be used for the upload indication.

```java
@Override
public FileUploadData getFileUploadData(Context context) {
    return new FileUploadData(R.id.my_upload_view, 
                context.getResources().getDrawable(R.drawable.upload_icon));
    // return null; for disabling upload indication display
}
```

> Note. To disable file upload indication, override `getFileUploadData` method and return `null`.   
> If upload view is not provided in the user input layout, or a view with the specified id is not found, the upload indication will not be available. 

### _Agent Typing indication_

In order to update the display of typing indication when agent types/stops typing, use `updateTypingState` method with `NanoAccess` reference.

```java
//to indicate agent is currently typing
nanoAccess.updateTypingState(true);

// agent stopped typing
nanoAccess.updateTypingState(false);

```

#### Agent typing view customization

Agent typing view display can be changed and customised by overriding method `ConversationViewsProvider::getAgentTypingSettingsProvider`. Typing indication can appear as text, image or both.  

The following properties are configurable:   
- **margins**, for positioning of the indication view. 
- **gravity**, aligning the view in the chat container.
- **drawable**, the image that will be displayed in the typing view. can be an id of animated vector drawable or a regular drawable. If not provided, image will not be displayed.
- **text**, the text that will be displayed in the typing view.   

```java
// changing default display of agent typing view.
@Override
public AgentTypingSettingsProvider getAgentTypingSettingsProvider() {
    AgentTypingSettingsProvider agentTypingSettingsProvider = 
                                new AgentTypingSettingsProvider();
    agentTypingSettingsProvider.setCompoundDrawable(R.drawable.typing_drawable);
    agentTypingSettingsProvider.setMargins(0, 12, 0, 56); // left, top, right, bottom - dp values
    agentTypingSettingsProvider.setCompoundText("please wait");
    return agentTypingSettingsProvider;
    // return null; to disable display of agent typing indication
}
```
> Notice: in order to prevent the "typing indication" over the chat's ongoing added elements, add margingTop to the input field in your user input layout.
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/user_input_custom_container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginTop="20dp"
    android:paddingLeft="4dp"
    android:paddingStart="4dp"
    android:paddingRight="4dp"
    android:paddingEnd="4dp">
...
</FrameLayout>
```
___

##### **_Check out sample in the following link: [ConversationDemo](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/ConversationDemo)_**