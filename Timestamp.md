
# Timestamp notation
The chat element creation time indication. The time when requests were posted and responses accepted.   
The timestamp is located in ChatTextView component, or provided by overriding ui implementations.

## <a id="chattextview"></a>ChatTextView
A ui component that handles the visual presentation of the chat element text, timestamp and status.

The view can be created both dynamically or be defined in layout xml.
``` xml
<com.nanorep.convesationui.views.ChatTextView
    android:id="@+id/textview"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:enable_timestamp="true" />
```

In chat bubble developer can use this implementation or provide its own as long as it implements the `ChatTextViewProvider`
``` kotlin
interface ChatTextViewProvider {
    var text: CharSequence?
    var time: Long

    fun setMovementMethod(movement: MovementMethod)

    // set default styles to use in case configured value not provided
    fun setDefaultStyle(defaultTimestampStyle: TimestampStyle?, 
                        defaultTextStyle: StyleConfig?)

    // sets the actual styles that should be used
    fun setStyle(textStyle: StyleConfig?, timestampStyle:TimestampStyle?)

    fun setStatus(@StatementStatus status:Long){}

    fun clear() {}
}
```

ChatTextView provides a dynamic layout of its component, which is determine on real time, according to the size that the text will occupy. If at the end of the text there's an un-whole line and the timestamp can fit there, the timestamp will appear slightly down to the text on this line, otherwise it will appear in a separate line completely.   

![alt](timestamp-under.png)     

![alt](timestamp-sameline.png)

## Display Configurations
The timestamp and the text style are defined by the following styling classes. 

``` kotlin
class StyleConfig(var size: Int? = null, var color: Int? = null, var font: Typeface? = null)

class TimestampStyle (var timePattern: String? = null, 
                        size:Int? = null, 
                        color: Int? = null, 
                        font: Typeface? = null) : StyleConfig(size, color, font)

```
With those classes, user can configure chat text and timestamp, text size, text color and font. With the TimestampStyle, user can define the timestamp date pattern. __Default date pattern__ that will be used if not changed is, `"hh:mm"`.   


The display style of both the text and the timestamp can be configured via varied options.

* **ConversationSettings**   
when conversation is created another call is made for the conversation "Console defined configurations".<sub><b>[cnf API]</b></sub>   
__**`app`**__ can override and/or provide non Console configurations, by providing a ConversationSettings object to the `NanoRep.initializeConversation` method.

    ``` java
    ConversationSettings settings = new ConversationSettings()
                                    .timestampConfig(enabled, 
                                                    new TimestampStyle("hh:mm:ss a",
                                                    getPx(11), 
                                                    Color.parseColor("#33aa33"), 
                                                    font) )
                                    .textStyleConfig(new StyleConfig(...));

    nanoAccess = NanoRep.initializeConversation(account, preConversation, connectionHandler,                                                                conversationListener, settings);                        
    ```   
    The chat elements ViewHolder, uses the `ChatElementController`, provided to it in the constructor, to provide the Settings configurations for the `ChatTextViewProvider` default styles.

    Timestamp feature can be disabled/enabled by the ConversationSettings. If was disabled, even if enabled on the view themselves, won't be available on the display. 

* **Layout resource xml file**   
As mentioned before, `ChatTextView` can be added to a layout xml resource file. Timestamp and text styles can be configured with the views attributes.
    ``` xml
    <declare-styleable name="ChatTextView">
        <attr name="enable_timestamp" format="boolean"/>
        <attr name="timestamp_margin_left" format="dimension"/>
        <attr name="timestamp_margin_top" format="dimension"/>
        <attr name="timestamp_font" format="string"/>
        <attr name="timestamp_textSize" format="dimension"/>
        <attr name="timestamp_textColor" format="color|reference"/>
        <attr name="timestamp_pattern" format="string"/>
        <attr name="chat_status_icon_style" format="reference|integer"
                value="@style/chat_textview_status_icon_style"/>
        <attr name="android:textSize"/>
        <attr name="android:textColor"/>
        <attr name="android:typeface" format="string"/>
        <attr name="android:text"/>
    </declare-styleable>

    decleration in layout xml resource file:
    <com.nanorep.convesationui.views.ChatTextView
                android:id="@+id/textview"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                app:enable_timestamp="true" 
                app:timestamp_textSize="10sp"
                app:timestamp_textColor="#a8a8a8"/>
    ```

    Configurations applied from settings are considered as default styles. If settings style are not available, each component has its own default display style.
    when style attributes are provided in the xml, they are taken as text and timestamp actual styles. When displayed, timestamp and the chat text, will appear according to those attributes.
    if some of the attributes, are not defined in the xml, the values will be taken from the timestamp/text default styles (settings, or views defaults).   

* **Dynamic Styles setting**   
    The ChatTextView, timestamp and text components, styles can also be configured dynamically on the element ViewHolder implementation.   
    ``` kotlin
    consider ViewHolder member:
    val bubbleText: ChatTextViewProvider

    protected open fun setDefaultStyles(styleConfig: StyleConfig?, 
                                        timestampStyle: TimestampStyle?){
        bubbleText?.setDefaultStyle(timestampStyle, styleConfig)
    }

    protected open fun setTextStyles(styleConfig: StyleConfig?, 
                                    timestampStyle: TimestampStyle?){
        bubbleText?.setStyle(styleConfig, timestampStyle)
    }
    ```

    Dynamic styles setting:   
    ```java
    Typeface fontface = getTypeface(view.getContext(), "great_vibes.otf");
    setTextStyles(new StyleConfig(getPx(26), Color.GREEN, fontface),
                new TimestampStyle("hh:mm:ss", getPx(24), Color.RED, fontface));
    ```
    - If current styles needs to be removed, using null values as style in the above methods won't take affect, use `StyleConfig.empty()` instead.   
    - Dynamic provided styles overrides xml provided attributes.

__Notice: if chat element's <mark>text style</mark> was configured, in settings or otherwise it will override the text look. If text contains HTML content the sections in the HTML that don't have specific style tags (color, size, font etc), will be displayed with the configured style.__

---

# Timestamp status icon    

The chat element status icon indication can be enabled/disabled by applying or not the status icon style reference. If style was not provided for the status icon, it considered disabled, and won't be displayed. 

The SDK provides a default status icon style that can be used or a different style can be defined in __**`app`**__ resources. Style definition for the status icon should contain all the attributes that needs to be changed, extending provided style won't provide the expected configuration.   

#### The icon status style attributes that can be manipulated are:
```xml
<declare-styleable name="ChatTextView_IconStyleAttributes">
    <attr name="chat_status_ok" format="reference|integer" />
    <attr name="chat_status_pending" format="reference|integer" />
    <attr name="android:layout_marginLeft"/>
    <attr name="android:layout_marginBottom" />
    <attr name="android:layout_height" />
    <attr name="android:layout_width" />
    <attr name="android:visibility" />
</declare-styleable>
```

#### The provided style:
```xml
<style name="chat_textview_status_icon_style">
    <item name="chat_status_ok">@drawable/mr_chatbot</item>
    <item name="android:layout_marginLeft">2dp</item>
    <item name="android:layout_marginBottom">2dp</item>
    <item name="android:layout_height">12dp</item>
    <item name="android:layout_width">15dp</item>
    <item name="android:visibility">gone</item>
</style>
```
Notice that default implementation doesn't provide an icon for the pending status. If this is the chat element status, no icon will be displayed. __**`app`**__ can provide its own style and add the icon for the pending status.
```xml
<style name="app_chat_status_icon_style">
    <item name="chat_status_ok">@drawable/status_ok</item>
    <item name="chat_status_pending">@drawable/status_pending</item>
    <item name="android:layout_marginLeft">2dp</item>
    <item name="android:layout_marginBottom">2dp</item>
    <item name="android:layout_height">12dp</item>
    <item name="android:layout_width">15dp</item>
    <item name="android:visibility">gone</item>
</style>

<com.nanorep.convesationui.views.ChatTextView
    android:id="@+id/textview"
    ...
    app:chat_status_icon_style="@style/app_chat_status_icon_style"
    app:enable_timestamp="true" />
```

Status Display can be changed after the chat element was already displayed on the chat screen by using ChatTextViewProvider, `fun setStatus(@StatementStatus status:Long)`. 
```kotlin
//available status values
const val StatusOk = 1L
const val StatusPending = -1L
const val StatusSame = 0L

@Retention(AnnotationRetention.SOURCE)
@IntDef(StatusOk, StatusPending, StatusSame)
annotation class StatementStatus

// setting status as ok
chatTextViewProviderInstance.setStatus(statusOk);
```

