## Using the search widget:

#### Auto Complete:

```java
Nanorep.getInstance().suggestionsForText(suggestion, new Nanorep.OnSuggestionsFetchedListener() {
    @Override
    public void onSuggestionsFetched(NRSuggestions suggestions, NRError error) {

    }
});
```
`[NRSuggestions](NRSuggestions)` contains all the related data for auto complete

#### Search:

```java
Nanorep.getInstance().searchText(text, new Nanorep.OnSearchResultsFetchedListener() {
    @Override
    public void onSearchResponse(NRSearchResponse response, NRError error) {

    }
});

```
`[NRSearchResponse](NRSearchResponse)` contains the list of search results

#### Submit a feedback:

```java
NRFAQLikeParams likeParams = new NRFAQLikeParams(result, feedbackText); likeParams.setLikeType(likeType);
likeParams.setAnswerId(result.getId());
Nanorep.getInstance().likeForFAQResult(likeParams, new Nanorep.OnLikeSentListener() {
    @Override
    public void onLikeSent(boolean success) { ... }
});
```

#### Get an article by articleId

```java
Nanorep.getInstance().fetchFAQAnswer(“articleId”, null, new Nanorep.OnFAQAnswerFetchedListener() {
    @Override
    public void onFAQAnswerFetched(NRFAQAnswer faqAnswer, NRError error) {

    }
});
```
`NRFAQAnswer` is an extension of `[NRQueryResult](NRQueryResult)` which contains all the data of the article

#### Kill the current session:

```java
Nanorep.getInstance().reset()
```

## Start the Nanorep UI:
___

#### *`Search Fragment:`*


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

`SearchInjector():` Is a class that being used to pass configurations from the hosting app to the Nanorep SDK.
If the hosting app don't send any new configuration it should use `new DefaultsInjector()`.

`getNRConfiguration()`: Contains all the data about the account like FAQs and dynamic text for dislike.
`getNRConfiguration().getGroups()`: An array of [NRFAQGroupItem](NRFAQGroupItem) which contains all FAQs.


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