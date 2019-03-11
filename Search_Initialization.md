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
                param2: contains the extra data (phonenumber)

            }
        });
```
>Note: All errors occurs at the SDK (except the `InitializationFailure`) are being passed to the app handling by the `onError` method.


## Start the Nanorep UI:
___

#### *`Search Fragment:`*

When `onConfigurationFetched()` is being called the configuration is ready and can be used:

```java
 getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, NRMainFragment.newInstance(new SearchInjector() {
                    @Override
                    public SearchViewsProvider getUiProvider() {
                        return myViewsProvider;
                    }
                }))
                .commitAllowingStateLoss();
```


#### *`Deep Linking:`*

Using the next snipped, the user can open an article directly.

```java

 // Extra data sample:
Map<String, String> map = new HashMap<>();
        map.put("example", "122222");

// DeepLinkFragment instance:
// deepLinkingServicesProvider injects the widget listener and the search provider to the fragment, it can be null
        DeepLinkFragment deepLinkFragment = DeepLinkFragment.newInstance(articleId, accountParams, new DeepLinkFragment.deepLinkingServicesProvider() {

            // The widget listener can be null - in that case the fragment creates its own listener.
            @Override
            public Nanorep.NanoRepWidgetListener getWidgetListener() {
                return myWidgetListener;
            }

            // The search views provider can be null - in that case the fragment takes Nanorep's default views
            @Override
            public SearchViewsProvider getSearchViewsProvider() {
                return myViewsProvider;
            }

        });

        // sets the extra data to the fragment instance (optional)
        deepLinkFragment.setArticleExtraData(map);

        getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, deepLinkFragment)
                .commitAllowingStateLoss();
```

`SearchInjector():` Is a class that being used to pass configurations from the hosting app to the Nanorep SDK.
If the hosting app don't send any new configuration it should use `new DefaultsInjector()`.

`getNRConfiguration()`: Contains all the data about the account like FAQs and dynamic text for dislike.
`getNRConfiguration().getGroups()`: An array of [NRFAQGroupItem](NRFAQGroupItem) which contains all FAQs.

__*Auto Complete*__
___

```java
Nanorep.getInstance().suggestionsForText(suggestion, new Nanorep.OnSuggestionsFetchedListener() {
    @Override
    public void onSuggestionsFetched(NRSuggestions suggestions, NRError error) {

    }
});
```

[NRSuggestions](NRSuggestions) contains all the related data for auto complete

__*Search*__
___

```java
Nanorep.getInstance().searchText(text, new Nanorep.OnSearchResultsFetchedListener() {
    @Override
    public void onSearchResponse(NRSearchResponse response, NRError error) {

    }
});

```

[NRSearchResponse](NRSearchResponse) contains the list of search results

__*Feedback*__
___

```java
NRFAQLikeParams likeParams = new NRFAQLikeParams(result, feedbackText); likeParams.setLikeType(likeType);
likeParams.setAnswerId(result.getId());
Nanorep.getInstance().likeForFAQResult(likeParams, new Nanorep.OnLikeSentListener() {
    @Override
    public void onLikeSent(boolean success) { ... }
});
```

__*Article*__
___

```java
Nanorep.getInstance().fetchFAQAnswer(“articleId”, null, new Nanorep.OnFAQAnswerFetchedListener() {
    @Override
    public void onFAQAnswerFetched(NRFAQAnswer faqAnswer, NRError error) {

    }
});

NRFAQAnswer an extension of [NRQueryResult](NRQueryResult) which contains all the data of the article
```
__*Kills the current session*__

___

```java
Nanorep.getInstance().reset()
```

### Sample Application

For a search demo app [Click Here](https://github.com/bold360ai/Bold360ai-Android-SDK-Samples/tree/master/SearchDemo)