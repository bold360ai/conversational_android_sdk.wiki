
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
conversationFragment.injectResponse("Starting live chat please wait for agent to connect...", StatementScope.SystemScope());

//or in case the handover is not possible due to connection problems:

conversationFragment.injectResponse("Failed to initiate live chat, please check your internet connection", StatementScope.SystemScope());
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
That can be done by using the request provided callback.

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

#### Agent Read Verification

In order to update the bubble status when the agent read the message, without passing a response yet, use the next function from the `NanoAccess` instance:

`nanoAccess.updateRequestStatus(statementRequest, StatusOk)`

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

While in handover chat state, we enable support for file upload. When the session starts the file upload icon appears next to the snd button. Currently we support only passage of the file upload event. the actual upload should be implemented by the app.
The event is passed to `ChatEventListener.onFileUploadClicked` implementation.

#### Upload view customization

The upload icon is configurable and can be changed, by overriding the following method on `ConversationViewsProvider`:

```java
@Override
public Drawable getFileUploadImage(Context context) {
    return someDrawable;
}
```

> Note: In order to disable the upload feature, provide `null` as icon drawable.

### _Agent Typing indication_

In order to notify the SDK of agent typing and display the typing UI, use `updateTypingState` method with `NanoAccess` reference.

```java
//to indicate agent is currently typing
nanoAccess.updateTypingState(true);

// agent stopped typing
nanoAccess.updateTypingState(false);

```

#### Agent typing view customization

Agent typing view can be customised by the app, by providing a `AgentTypingSettingsProvider` object in `ConversationViewsProvider`.  
The following can be changed: margins, gravity, typing drawable, typing text.
* Typing indication can appear with both text and image or one of the above.   
Typing drawable - provided as drawable resource id. We support both vector drawable and regular drawable. If provided value is `null`, no image will be displayed.

```java
// applying settings for the agent typing view.
@Override
public AgentTypingSettingsProvider getAgentTypingSettingsProvider() {
    AgentTypingSettingsProvider agentTypingSettingsProvider = new AgentTypingSettingsProvider();
    agentTypingSettingsProvider.setCompoundDrawable(R.drawable.ic_more_horiz_black_24dp);
    agentTypingSettingsProvider.setMargins(0,0,0, 105);
    agentTypingSettingsProvider.setCompoundText("please wait");
    return agentTypingSettingsProvider;
}
```

## Basic Sample

> **_Follow instruction in the following link: [ConversationDemo](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/ConversationDemo) sample_**