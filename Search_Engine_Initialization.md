# The Search SDK engine's Initialization

_The Search SDK engine uses the Single Tone design pattern, hence it uses the same instance for the entire SDK session._

## Set the Account Params

```java
AccountParams accountParams = new AccountParams(accountName, knowledgeBase);

// OR

AccountParams accountParams = new AccountParams(accountName, knowledgeBase, apiKey);
```

### Set an Initial context

In order to set an initial context use the following:

```java
HashMap nrContext = new HashMap<String, String>();
nrContext.put("ContextKey", "ContextValue");
accountParams.setContext(nrContext);
```

### Set the account params properties

```java
accountParams.setLabelsMode(true/false);
accountParams.setSupportCenterMode(true/false);
accountParams.setOpenLinksInternally(true/false);
accountParams.setContextExclusivity(true/false);
```

## Initializing the Search SDK's engine

```java
Nanorep.initialize(accountParams);
Nanorep nanorepInstance = Nanorep.getInstance();
nanorepInstance.setHttpRequestTimeout(15);
```

> Note: It is the app's responsibility to [clear the SDK's Engine instance](https://github.com/bold360ai/conversational_android_sdk/wiki/Search-usage#clear-nanorep-engine-instance) when it is no longer in use

## Setting the WidgetListener (`NanoRepWidgetListener`)

The WidgestListener is used by the app to interact with the search SDK.
it includes the following:

* `void onConfigurationFetched()` - When being called the configuration is ready and can be used.
* `void onInitializationFailure()` - InitializationFailure error occurred
* `void onEmptyDataResponse()` - An empty response has been received - failed to create a session
* `void onChannel(NRChanneling.NRChannelingType channelingType, Object extraData)` - Handle channeling - currently is being called only for Phone channel
* `void personalInfoWithExtraData(String channelDescription, String extraData, NRExtraDataListener listener)` - A function that gives the ability of adding extra data to the channels
* `void onSubmitSupportForm(String formData, ArrayList<String> fileUploadPaths)` - A callback of a form submission
* `void onCachedImageRequest(String url, NRCachedImageResponder responder)` - Fetch bitmap from network, cache or other resources to use at the labels menu

In addition it also includes:
`void onError(NRError error)` - All the errors that occur at the SDK (except the `InitializationFailure` error) are being passed to the app by the `onError` method.
For farther information about the error handling at the search widget, please follow the next [link](SearchErrorHandling).

**Adding the widget listener to the engine:**
```java
nanorepInstance.setWidgetListener(WidgetListener Concrete class instance)
```