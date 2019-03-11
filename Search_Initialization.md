## Search engine Initialization

### Set the Account Params:
```java
AccountParams params = new AccountParams(AccountName, KnowledgeBase);

// --- In order to set a starting context use the following: ---
HashMap nrContext = new HashMap<String, String>();
nrContext.put("ContextKey", "ContextValue");
params.setContext(nrContext);
// ---

Nanorep.initialize(accountParams)
Nanorep.getInstance().setWidgetListener(new Nanorep.NanoRepWidgetListener() {

            @Override
            public void onError(NRError error) {
            }

            @Override
            public void onConfigurationFetched() {
            }

            @Override
            public void onCachedImageRequest(String url, Nanorep.NRCachedImageResponder responder) {
            }

            @Override
            public void onInitializationFailure() {
            }

            @Override
            public void personalInfoWithExtraData(String channelDescription, String extraData, NRExtraDataListener listener) {
            }

            @Override
            public void onSubmitSupportForm(String formData, ArrayList<String> fileUploadPaths) {
            }

            @Override
            public void onEmptyDataResponse() {
            }

            @Override
            public void onChannel(NRChanneling.NRChannelingType channelingType, Object extraData) {
                Here the hosting app control what to do whan a channel have clicked.
                For now it brings only the phone channel control:

                param1:  NRChanneling.NRChannelingTypepublic = PhoneNumber
                param2: contains the extra data (phoneNumber)

            }
        });
```
>Notes: 

1. All errors occurs at the SDK (except the `InitializationFailure`) are being passed to the app handling by the `onError` method.
For farther information about the error handling at he search widget, please follow the next [link](SearchErrorHandling).

2. When `onConfigurationFetched()` is being called the configuration is ready and can be used

### Sample Application

For a search demo app [Click Here](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/SearchDemo)