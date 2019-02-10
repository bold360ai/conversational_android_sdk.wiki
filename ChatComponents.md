# Chat components
Conversation is built upon chat elements displayed on the conversation screen.   
Chat element can either be outgoing element, user request, or incoming element, response to a request.   
   
### **Outgoing element**   
The "User" side of the conversation. Usually this element is a request or a question from the user to the agent. The outgoing element can be, a typed user input, a user selection from a set of options, or a continuance information following a previous request.

#### Outgoing Ui component   
The outgoing ui element is configured and handled by `BubbleLocalViewHandler`.
This class can be overridden by extending **it** or extending `ChatElementViewHolder`.
If was overridden, the method `getLocalBubbleViewHolder` in [`ConversationViewsProvider`](ConversationViewsProvider#conversationviews) should be overridden and return the extending class.
```java
public class OverrideLocalViewHolder extends BubbleLocalViewHolder {

    public OverrideLocalViewHolder(View itemView,    
                                    ChatElementController controller) {
        super(itemView, controller, (ChatTextView) itemView.findViewById
                                            (R.id.local_bubble_message_textview));

        // dynamically applying text styles to the >>local<< chat bubble 
        Typeface fontface = getTypeface(itemView.getContext(), "great_vibes.otf");
        setTextStyles(new StyleConfig(getPx(26), 
                        itemView.getResources().getColor(android.R.color.white), 
                        fontface),
                        new TimestampStyle("hh:mm:ss", getPx(24), Color.RED, 
                        fontface));
    }
}

public class MyViewsProvider extends ConversationViewsProvider {
    ...

    @Override
    public ChatElementViewHolder getLocalBubbleViewHolder(View view, 
                                        ChatElementController controller) {
        return new OverrideLocalViewHolder(view, controller); 
    }
}
```
The outgoing view layout can also be overridden. Make sure the textView id that is configured in the layout matches the id used in the view holder.    
```java
public class MyViewsProvider extends ConversationViewsProvider {
    ... 
    // override this method to change the local bubble look
    @Override
    public int getLocalBubbleLayout() {
        return R.layout.outgoing_layout;
    }
}
```
The super class of `BubbleLocalViewHolder`, `BubbleViewHolder` expect to receive a `ChatTextViewProvider` implementor instance. The default is ChatTextView. That's the view that will display the outgoing text (and timestamp if enabled, as layout dictates).   
```kotlin
interface ChatTextViewProvider {
    var text: CharSequence?
    var time: Long

    fun setMovementMethod(movement: MovementMethod)

    // overrides provided defaults
    fun setDefaultStyle(defaultTimestampStyle: TimestampStyle?, 
                            defaultTextStyle: StyleConfig?)

    // set styles
    fun setStyle(textStyle: StyleConfig?, 
                    timestampStyle:TimestampStyle?)

    fun setStatus(@StatementStatus status:Int){}

    fun clear() {}
}
```
```java
super(itemView, controller, (ChatTextViewProvider) itemView.findViewById
                                            (R.id.text_view_provider_id));
```
In order to use regular Textview-s instead of the `ChatTextView', user can create a wrapper class that will handle the text and timestamp views, and implement the `ChatTextViewProvider` interface. This class can then be passed in the view holder syb class.
```java
class MyChatText implements ChatTextViewProvider{

    private final TextView textView;
    private final TextView timestampView;

    public MyChatText(TextView text, TextView timestamp){
        this.textView = text;
        this.timestampView = timestamp;
    }

    @Nullable
    @Override
    public CharSequence getText() {
        return textView.getText();
    }

    @Override
    public void setText(@Nullable CharSequence charSequence) {
        textView.setText(charSequence);
    }

    @Override
    public long getTime() {
        return Long.getLong(timestampView.getText().toString());
    }

    @Override
    public void setTime(long l) {
        timestampView.setText(l+"");
    }

    @Override
    public void setMovementMethod(@NotNull MovementMethod movement) {
        ...
    }

    @Override
    public void setDefaultStyle(@Nullable TimestampStyle defaultTimestampStyle,
                                @Nullable StyleConfig defaultTextStyle) {
        ...
    }

    @Override
    public void setStyle(@Nullable StyleConfig textStyle, 
                         @Nullable TimestampStyle timestampStyle) {
        ...
    }
}
```


### **Incoming element**
The "Agent" chat side. This element displays, responses to user queries, offers and suggestions, etc. 

#### Incoming Ui component   
The incoming ui element is configured and handled by `BubbleRemoteViewHolder`.
This class provides data handling of common incoming content. It updates the chat element displayed text and the different options lists for user selection.   

The default provided UI layout, contains a [`ChatTextView`](Timestamp#chattextview) for the response content display, and lists views to display quick and persistent options, if available.    

The `BubbleRemoteViewHolder` can be overridden by extending **it** or extending `ChatElementViewHolder`. If was overridden, the method `getRemoteBubbleViewHolder` in [`ConversationViewsProvider`](ConversationViewsProvider#conversationviews), should be overridden as well and return the new view holder. 
```java
class RemoteOverridingViewHolder extends BubbleRemoteViewHolder{
    ...

    // adding image to the chat bubble to indicate agent type
    @Override
    public void bind(@NonNull ChatElement element, int position
                                                 , int totalCount) {
        
        super.bind(element, position, totalCount);

        ...

        RemoteOptionsChatElement remoteChatElement = 
                                    (RemoteOptionsChatElement) element;
        avatarImageView.setImageResource(remoteChatElement.getAgentType()
                                            .equals(AgentType.Live) ?
                                            R.drawable.jioagentlive :
                                            R.drawable.jioagentbot);
    }
}

public class MyViewsProvider extends ConversationViewsProvider {
    ... 

    public ChatElementViewHolder getRemoteBubbleViewHolder(View view, 
                                            ChatElementController controller) {
        return new RemoteOverridingViewHolder(view, controller);
    }
```
As with local element, the remote element layout can be changed. This can be done by overriding `getRemoteBubbleLayout` in `ConversationViewProvider`
make sure to keep the views ids that are used by the view holder.
The `BubbleRemoteViewHolder` expect to get on constructor a `RemoteResourcesDefiner` implementation. This interface defines the sources that are needed for the viewHolder functionality, and enable the user to change views and resources ids in his layout as he want. The remote view holder requests the resources ids from this implementation, ids are not hard coded.
```kotlin
internal interface RemoteResourcesDefiner {
    val textViewId: Int

    val persistentOptionsContainerViewId: Int
    val persistentOptionLayout: Int
    val persistentOptionTextViewId:Int

    val readmoreViewId: Int
    val quickOptionsViewId: Int
}
```
By default `BubbleRemoteViewHolder` is using `RemoteResourcesProvider` implementation.
User can provide a whole new `RemoteResourcesDefiner` implementation, or extend the default implementation and change the ids he needs.
```kotlin
open class RemoteResourcesProvider : RemoteResourcesDefiner {

    override val textViewId: Int
        get() = R.id.viewholder_remote_bubble_message_textview

    override val persistentOptionsContainerViewId: Int
        get() = R.id.vh_remote_inner_options

    override val persistentOptionLayout: Int
        get() = R.layout.viewholder_persistent_option

    override val persistentOptionTextViewId: Int
        get() = R.id.persistent_option_button

    override val readmoreViewId: Int
        get() = R.id.viewholder_bubble_readmore_textview

    override val quickOptionsViewId: Int
        get() = R.id.viewholder_remote_bubble_outbubble_options_recycler
}
```
In order to override the default ids provider, override `getRemoteBubbleViewHolder` in `ConversationViewsProvider` and pass the custom implementation.
```java
class MyConversationUiProvider extends ConversationViewsProvider {
…
 
@Override
public ChatElementViewHolder getRemoteBubbleViewHolder(View view, ChatElementController controller) {
    return new BubbleRemoteViewHolder(view, new MyRemoteResources(), controller);
}
 
class MyRemoteResources extends RemoteResourcesProvider {

    @Override
    public int getTextViewId() {
        return R.id.my_text_view;
    }

    @Override
    public int getPersistentOptionLayout() {
        return R.layout.my_persistent_layout;
    }
}
```


### _Carousel element_
This element is a Carousel type response.
It displays list of items each has multiple options. [read more..](CarouselElement)

---

### _Feedback element_
Enables the user to give positive/negative feedback while chat in progress. [read more..](Feedback)

---

### Tips:

1. How to Customize Chat elements UI, not only by `ConversationViewsProvider`. [read more..](DynamicBubbleChange)


<sub>__**More to come...**__</sub> 


