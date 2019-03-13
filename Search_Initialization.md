## Search engine Initialization

*`Set the Account Params:`*
```java
AccountParams accountParams = new AccountParams(accountName, knowledgeBase);

/*
In order to set a starting context use the following:
HashMap nrContext = new HashMap<String, String>();
nrContext.put("ContextKey", "ContextValue");
params.setContext(nrContext);
*/

// Set the account params properties
accountParams.setLabelsMode(true);
accountParams.setOpenLinksInternally(false);
accountParams.setContextExclusivity(false);
```

*`Initialize the Nanorep engine:`*
```java
Nanorep.initialize(accountParams);
Nanorep nanorepInstance = Nanorep.getInstance();
nanorepInstance.setHttpRequestTimeout(15);
nanorepInstance.setWidgetListener(new WidgetListenerInstance)
```

#### WidgetListener (_NanoRepWidgetListener_)
The `WidgetListener` interface is being used to interact between the app and the search SDK. it includes the following:

* `void onConfigurationFetched()` - When being called the configuration is ready and can be used.
* `void onInitializationFailure()` - InitializationFailure error accrued
* `void onEmptyDataResponse()` - An empty response has been received - failed to create a session
* `void onChannel(NRChanneling.NRChannelingType channelingType, Object extraData)` - Handle channeling - currently is being called only for Phone channel
* `void personalInfoWithExtraData(String channelDescription, String extraData, NRExtraDataListener listener)` - A function that gives the ability of adding extra data to the channels
* `void onSubmitSupportForm(String formData, ArrayList<String> fileUploadPaths)` - A callback of a form submission
* `void onCachedImageRequest(String url, NRCachedImageResponder responder)` - Fetch bitmap from network, cache or other resources to use at the labels menu

In addition it also includes:
`void onError(NRError error)` - All errors occurs at the SDK (except the `InitializationFailure` error) are being passed to the app handling by the `onError` method.
For farther information about the error handling at he search widget, please follow the next [link](SearchErrorHandling).

### Sample Application

For a search demo app [Click Here](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/SearchDemo)