# Feedback

#### There are 2 types of supported feedback implementations provided by the SDK.

## 1. Timed Feedback    
Once enabled in console, after every article response, according to configured timeout period, if no new requests were posted to the BE, the feedback element will be injected to the chat. Feedback element is enabling the user to post a positive/negative feedback regrading the chat up to now.   
The feedback is not givan on a specific article/response.   

<img alt='enable timed feedback in console' src='images/Console-enable-Timed-feedback.png' width=90%/>

The Timed Feedback appears in the format of a response and quick options, user can choose from.

## 2. Article Feedback <sub>(Instant feedback)</sub>   
Once enabled in console, after every article response a feedback element will be injected to the chat, enabling the user to give his feedback on the specific article.

<img alt='enable timed feedback in console' src='images/Console-enable-instant-feedback.png' width=90%/>

Instant feedback can be displayed with Textual/Iconic look, according to configurations.

Provided implementation:
### Iconic feedback:   

<img alt='idle iconic feedback' src='images/iconic-idle-feedback.png' width=50%/>

<img alt='positive iconic feedback' src='images/iconic-positive-feedback.png' width=50%/>

### Textual feedback:   

<img alt='idle textual feedback' src='images/textual-idle-feedback.png' width=50%/>

<img alt='negative textual feedback' src='images/textual-negative-feedback.png' width=50%/>


<img alt='negative textual feedback in readmore' src='images/readmore-textual-negative-feedback.png' width=50%/>

### How to change feedback look?
The instant feedback display can be override by the app.
The overriding feedback view should implement `FeedbackUIAdapter` interface.

```kotlin
interface FeedbackUIAdapter : ViewContainer {

    fun setFeedback(feedback: String){}

    fun setLabel(label: String){}

    fun setOptions(feedbackOption: List<Pair<String, FeedbackOption>>){}

    fun setListener(listener: FeedbackListener){}

    fun setStyleConfig(styleConfig: StyleConfig){}
}
```
The overriding view should be provided on the `ConversationViewsProvider` extending implementation.
```java
class MyConversationUiProvider extends ConversationViewsProvider {

        MyConversationUiProvider() {
            super(new MyCarouselViewsProvider(), new FeedbackUIProvider() {
                @NotNull
                @Override
                public FeedbackUIAdapter getFeedbackUIAdapter(@NotNull Context context, int feedbackDisplayType) {
                    return new FeedbackViewDummy(context);
                }
            });
        }
    .....
}
```
