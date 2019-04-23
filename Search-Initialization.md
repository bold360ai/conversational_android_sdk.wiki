# Global setting

#### Start the Nanorep UI:
___
When `onConfigurationFetched()` is being called the configuration is ready and can be used:

```java
 getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, NRMainFragment.newInstance(), NRMainFragment.TAG)
                .addToBackStack(null)
                .commit();
```

__*Deep Linking*__
___
Using the next snipped, the user can open an article directly.

```java

Map<String, String> map = new HashMap<>();
        map.put("example", "122222");

        Fragment deepLinkFragment = DeepLinkFragment.newInstance(articleId, accountParams);

        deepLinkFragment.setArticleExtraData(map);

        getSupportFragmentManager()
              .beginTransaction()
              .replace(R.id.content_main, deepLinkFragment)
              .addToBackStack(null)
              .commit();
```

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