# ConversationListener
A listener interface that enables the application to control the conversation. Enables the application to react to events that are triggered within the conversation SDK, handle errors and activate action according to notifications. 

An implementation of this interface is passed both on nanorep conversation initialization and on instantiation of the NRConversationFragment.


```java
NanoRep.initializeConversation(nrAccount, conversationListenerImpl);



public interface ConversationListener {

    void onConversationIdUpdated(String conversationId);

    void onConversationTermination(Conversation conversation);

    void onMissingEntities(StatementResponse response, NRConversationEngine.MissingEntitiesHandler handler);

    void handlePersonalInformation(String methodName, NRPrivateInfo privateInfo);

    void onError(@NotNull NRError error);

    void onInitializeChatHandover();

    void onChatHandoverInput(String input);

    void onPhoneNumberNavigation(String phoneNumber);

    boolean onUrlNavigation(String url); // returns weather link could be activated

    void onInAppNavigation(String navTo);
}
```

## What and Why
- **onConversationIdUpdated** - once the conversation was initialized, a conversation creation API is posted to the server, and if all succeeded, the outcome is a ConversationId. This id is needed for all other requests to the server. The conversation id is passed to the application on the `onConversationIdUpdated` event. Once that event occurred, the [NRConversationFragment](ConversationFragment) can be added to the applications activity.   
__**Notice,**__ The conversation fragment should not be added more than once. This event may happen more than once, in case the conversationId becomes invalid or expired. So before adding the fragment to the application, make sure it was not added before.
    ```java
    @Override
    public void onConversationIdUpdated(String conversationId) {
        
        ...

        FragmentManager fragmentManager = getFragmentManager();

        // check if the fragment can be added, by validating the state of the fragmentManager
        // and if the fragment was not already in the backstack.
        if(fragmentManager == null || fragmentManager.isStateSaved() || 
                        fragmentManager.findFragmentByTag(CONVERSATION_FRAGMENT_TAG) != null) {
            return;
        }

        // fragment can be added:
        conversationFragment = NRConversationFragment.newInstance(new ConversationInjector() {
            @Override
            public ConversationListener getListener() {
                return null;
            }

            @Override
            public ConversationViewsProvider getUiProvider() {
                return null;
            }


            @Override
            public HistoryHandler getHistoryHandler() {
                return null;
            }
        }));

        fragmentManager.beginTransaction()
                .replace(R.id.content_main, conversationFragment.get(), CONVERSATION_FRAGMENT_TAG)
                .addToBackStack(null)
                .commit();

    }
    ```

<sub>_**more to come...**_</sub>    