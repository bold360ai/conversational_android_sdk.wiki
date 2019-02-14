
# Integrating with Conversation SDK

The SDK provides conversational capabilities, with Bot or with Live agent. The SDK provides a fully functional UI that can be integrated into an existing app.

## Using in your projects
Add a dependency to the SDK   

### Gradle
```gradle
compile 'com.nanorep.conversation:ui:1.4.5'
```

### Maven 
```maven
<dependency>
    <groupId>com.nanorep.conversation</groupId>
    <artifactId>ui</artifactId>
    <version>1.5.3.8</version>
</dependency>
```
---

## How to start a conversation

1. ### Initializing conversation session
   Conversation session is required as starting point for all chat types.

   1. #### _Create an account instance_
      The Account contains your company's customer details. 
      ```java
      NRAccount  nrAccount = new NRAccount(ACCOUNT_NAME, API_KEY,    
                                    KNOWLEDGE_BASE, SERVER, MAP_OF_CONTEXTS);
      ```

    2. #### _Create a ConversationStateListener implementation_
       This protocol defines the states and events notifications that may raised by the SDK, and provide the app the ability to react as needed.
        ```kotlin
        interface ErrorListener{
            fun onError(error: NRError){}
        }

        interface ConversationStateListener : ErrorListener{

            fun onConversationIdUpdated(conversationId: String) {}

            fun onConversationTermination(conversation: Conversation){}

            fun onMissingEntities(response: StatementResponse, 
                                handler: NRConversationEngine.MissingEntitiesHandler){}

            fun handlePersonalInformation(methodName: String, privateInfo: NRPrivateInfo){}

            fun onInitializeChatHandover(){}

            fun onChatHandoverInput(statementRequest: StatementRequest){}
        }
        ```

    3. #### _Initialize nanorep conversation session_
 
       ```java
       NanoRep.initializeConversation(nrAccount, conversationListener);
       ```


2. ### Open the conversation Screen
   The SDK provides chat screen implementation with `NRConversationFragment`.   
   
   1. #### Create ChatServicesInjector  _<sub>[Optional]</sub>_
   The injector enables "injection" of services needed for the chat functionality from outside the fragment.   
   <sub>(can be used for testings)</sub>
   **Injected services**:    
   - Instance of `ConversationViewsProvider` or sub class. This service enables app to override the UI defaults which are provided by the SDK.
   - Instance of `HistoryProvider` - To enable history support.   
   ```kotlin
   interface ChatServicesInjector {

     fun getUiProvider(): ConversationViewsProvider? 
                            = ConversationViewsProvider(CarouselViewsProvider())

     fun getHistoryProvider(): HistoryProvider? 
                                = DummyHistoryProvider()
    }
   ```
   By default SDKs instance of ConversationViewsProvider will be used, and history will not be supported.

   2. #### Create ChatEventListener  _<sub>[Optional]</sub>_
   This interface enables the app to receive events from the chat ui component and to react to actions user activated on the chat screen, which are not handled internally in the SDK, and are open to app logic.
   ```kotlin
   interface ChatEventListener : ErrorListener{

     fun onPhoneNumberNavigation(phoneNumber: String){}

     fun onUrlNavigation(url: String): Boolean {return false}  

     fun onInAppNavigation(navTo: String) {}

     fun onChatLoaded(){}
   }
   ```

   3. #### Create chat Fragment
   An instance of `NRConversationFragment` should be created and transitioned into the fragment manager.
   
   > In case the device is connected to a network it's **best** to create the fragment once `ConversationId` is available (on `conversationListener:onConversationIdUpdated` event). 
   ```java
   @Override
    public void onConversationIdUpdated(String conversationId) {
      ...

      FragmentManager fragmentManager = getFragmentManager();
      //makes sure that fragment creation can be done, and that the fragment was not already created.
      if(fragmentManager == null || fragmentManager.isStateSaved() || 
                fragmentManager.findFragmentByTag(CONVERSATION_FRAGMENT_TAG) != null) {
        return;
      }

      conversationFragment = NRConversationFragment.newInstance(ChatServicesInjector,
                                                             ChatEventListener)
      fragmentManager.beginTransaction()
                .replace(R.id.content_main, conversationFragment, CONVERSATION_FRAGMENT_TAG)
                .addToBackStack(null)
                .commit();
      ...
    }            
   ```

   4. #### wait for OnChatLoaded
    When the conversation fragment done loading, it raises an `OnChatLoaded`event that will be passed on `ChatEventListener`. Once this event is raised the chat is ready to receive injections of messages, requests, responses and user inputs.    
    *Injections that will be executed before this event, will fail.*
