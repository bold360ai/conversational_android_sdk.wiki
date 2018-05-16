# Steps to initializing a Conversation


## 1. Configuring the app build.gradle file

In order to work with the conversation SDK, the SDK's dependency should be added.

```gradle
dependencies {
    ...

    compile 'com.nanorep.conversation:ui:1.4.5'
    
    ...
}
```
---

## 2. Initializing Conversation
In order to start a conversation, the nanorep components should be initialized.

 * #### _Create NRAccount instance_
This object defines the user account params, details about the knowledge base that should be used etc.

```java
NRAccount  nrAccount = new NRAccount(ACCOUNT_NAME, API_KEY,    
                            KNOWLEDGE_BASE, SERVER, NULLABLE_MAP_OF_CONTEXTS);
```

* #### _Implement the ConversationListener interface_
By implementing this interface, the app can receive events, errors, action notifications, during conversation.
```java
public class ConversationListenerImpl implements ConversationListener{

        @Override
        public void onConversationIdUpdated(String conversationId) {
            
        }

        @Override
        public void onConversationTermination(Conversation conversation) {

        }

        @Override
        public void onMissingEntities(StatementResponse response, NRConversationEngine.MissingEntitiesHandler handler) {

        }

        @Override
        public void handlePersonalInformation(String methodName, NRPrivateInfo privateInfo) {

        }

        @Override
        public void onError(@NotNull NRError error) {

        }

        @Override
        public void onInitializeChatHandover() {

        }

        @Override
        public void onChatHandoverInput(String input) {

        }

        @Override
        public void onPhoneNumberNavigation(String phoneNumber) {

        }

        @Override
        public boolean onUrlNavigation(String url) {
            return false;
        }

        @Override
        public void onInAppNavigation(String navTo) {

        }
    }
```

* #### _Initialize nanorep conversation_
 
```java
NanoRep.initializeConversation(nrAccount, conversationListener);
```

---
## 3. Open the conversation Screen
Instantiate and add `NRConversationFragment` to the application.

The **recommended** location to do so, is once we know that the conversation was created successfully and we can now post requests to the KB. That point provided to the app with the conversationListener:onConversationIdUpdated event.
`onConversationIdUpdated` is called with the updated conversationId value.
at this point app can instantiate and add the `NRConversationFragment` to the application.

>_**Notice,** `onConversationIdUpdated` may be called multiple times, in case conversation id got invalid or expired and a new conversation was recreated. <U>Conversation fragment should be added to the application only once.</u>_

NRConversationFragment receives as parameter on its instantiation, a `ConversationInjector`. With the injector we're "injecting" components implementations to the fragment (same as using setters, but passing only one object). The injector can be `null`. If so the `DefaultsInjector` will be used and NRConversationFragment will use default components.

```java
public interface ConversationInjector {

    @Nullable
    ConversationListener getListener();

    @Nullable
    ConversationViewsProvider getUiProvider();

    @Nullable
    HistoryHandler getHistoryHandler();



    class DefaultsInjector implements ConversationInjector {

        @Override
        public ConversationListener getListener() {
            return new ConversationListener.DummyConversationListener();
        }

        @Override
        public ConversationViewsProvider getUiProvider() {
            return new ConversationViewsProvider(new CarouselViewsProvider());
        }

        @Override
        public HistoryHandler getHistoryHandler() {
            return new HistoryHandler(new HistoryProvider.DummyHistoryProvider(), true);
        }
    }
}
```

Add the NRConversationFragment to the application as follows:

```java
@Override
public void onConversationIdUpdated(String conversationId) {
    FragmentManager fragmentManager = getFragmentManager();

    //makes sure that fragment creation can be done, and that the fragment was not already created.
    if(fragmentManager == null || fragmentManager.isStateSaved() || 
                fragmentManager.findFragmentByTag(CONVERSATION_FRAGMENT_TAG) != null) {
        return;
    }

    conversationFragment = NRConversationFragment.newInstance()

    fragmentManager
        .beginTransaction()
        .replace(R.id.fragment_container, conversationFragment, CONVERSATION_FRAGMENT_TAG)
        .addToBackStack(null)
        .commit();
}
```
Create NRConversationFragment with injector can be done as follows:
```java
conversationFragment = NRConversationFragment.newInstance(new ConversationInjector() {
            @Override
            public ConversationListener getListener() {
                return conversationListenerImpl; 
                // can either be null, same implementation passed to the 
                // initialization or a new listener
            }

            //can be null or extension to the `ConversationViewsProvider`
            @Override
            public ConversationViewsProvider getUiProvider() {
                return null; 
            }

            // can be null or a HistoryHandler instance
            @Override
            public HistoryHandler getHistoryHandler() {
                return null;
            }
        }));
```

When conversationFragment done loaded, it will raise an event `OnChatLoaded` on the `ConversationListener`, indicating that load finished, and chat fragment is ready to receive requests and inputs. Requests that are injected before this event, will fail with StatementError (reason = `IllegalStateError`). 

---
> _**Once the NRConversationFragment is up and onChatLoaded received, user can start "chatting" with the different available agents.**_
--- 



[<sub>**Advanced conversation configuration...**</sub>](AdvancedConversationConfiguration)