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

#### Clear the current session:

```java
Nanorep.getInstance().clearSession()
```

#### Clear Nanorep engine instance:

```java
 Nanorep.clearInstance();
```
**> Note: It is the hosing app's responsibility to clear the instance of the engine when it is no longer in use.**