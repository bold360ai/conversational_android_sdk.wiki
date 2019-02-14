
# Configuration

## Conversation Settings
Defines supported features, the global look of chat text and timestamp, etc.   

__Some properties can be configured in "Console"__
```json
{
    "conversationSettings": {
            "data": {
                "requireAPIKey": false,
                "channelsEnabled": true,
                "feedbackEnabled": true,
                "feedbackTimeout": 12,
                "feedbackText": "Whats up?",
                "askAgent": false,
                "showSupportCenterLink": false,
                "multiResultsHeader": "I found several answers, please select an option, or rephrase. For an agent type live chat."
            }
        },
    "voiceEnabled": false,
    "customNoAnswersText": "No results for '{QUERY}'. Try a different phrasing or ask an agent. Test"
}
```

__Other settings can be applied, and "Console" settings can be override__   
On conversation creation,  **`app`** can pass a `ConversationSettings` instance with custom configurations.
```java
ConversationSettings settings = new ConversationSettings().disableFeedback()
                .speechEnable(true).enableMultiRequestsOnLiveAgent(true)
                .timestampConfig(true, new TimestampStyle("EEE,dd.MM HH:mm",
                        getPx(11), Color.parseColor("#33aa33"), null) )
                .enableOfflineMultiRequests(true) // defaults to true
                .datestamp(true, new FriendlyDatestampFormatFactory(getContext()))
                .textStyleConfig(new StyleConfig(getPx(23), Color.BLUE, null));

NanoRep.initializeConversation(account, conversationListener, prevConversation, settings);
```

*`ConversationSettings` can't be changed after conversation initialization.*   

Once conversation is created, custom settings will be merged with "Console" configurations.   
*Custom configurations has priority over "Consol" configurations.*__

>### __Available Settings:__ 
* __timeStamp__ - Chat element, send/receive time display in a configured date, time, format.
    ```java
    String displayFormat = "EEE,dd.MM HH:mm";//exp: Tue, 13.04 12:52
    timestampConfig(enable, new TimestampStyle(displayFormat, textSize, textColor, textFont))
    ```
   
* __textStyleConfig__ - Configures the font properties used to display all chat elements.   
*<u>In case the article HTML contains font colo/size definitions, those will be prioritized</u>* 
    ```java
    textStyleConfig(new StyleConfig(textSize, textColor, textFont))
    ```

* __Timed feedback display__ - If enabled, displays a feedback requests to the user after configured interval of non active conversation.   
_Feature can be enabled/disabled in "Console"._     

    <img alt='console-feedback-settings' src='images/console-feedback.png' width=85%/>  
       
    _Via custom settings, user can:_   
    - Disable timed feedback feature: `disableFeedback()`.     
    - Set the timeout interval before the feedback displays to the end user: `feedbackTimeout(milliseconds)`.    

    </br><img alt='timed-feedback' src='images/timed-feedback.png' width="50%"/>

 
* __speechEnable__ - enable/disable voice recognition. If enabled there will be displayed a microphone icon next to the input field, enable user to record a request instead of typing it.   
[more about voice recognition...](SpeechRecognition.md)     
    </br>
    <img alt='User input mic' src='images/input-mic.png' width="50%"/>  

* __enableMultiRequestsOnLiveAgent__ - Defines whether user can insert multiple queries, inputs, while converting with a live agent and does not need to wait for a reply on each input.   
`enableMultiRequestsOnLiveAgent(enable)`   

* __enableOfflineMultiRequests__ - Defines whether user can insert multiple queries, inputs, while the device is offline.(all agents)   
`enableOfflineMultiRequests(enable)`   

* __datestamp__ - Configures the date header like elements which indicate the date of the displayed conversation elements.
           
    <img alt='datestamp-date' src='images/datestamp-3.png' width='50%' /> 
    <img alt='datestamp-tuesday' src='images/datestamp-1.png' width=50% />  
    <img alt='datestamp-today' src='images/datestamp-2.png' width=50%/>

    Custom configuration enables the **`app`** to configure datestamp format factory and define how to display the header for a specific date. By default the `DatestampFormatFactory` factory will be used. All headers will be displayed as date representation with the following pattern: "`EEE, d MMM, yyyy`".      

    <img alt='datestamp-today' src='images/datestamp-default.png' width=50%/>

    The SDK provides another factory which displays the header in a more user friendly manner. `FriendlyDatestampFormatFactory`.   
    To change default factory use: `datestamp(true, new FriendlyDatestampFormatFactory(getContext()))`  

    <img alt='datestamp-today' src='images/datestamp-2.png' width=50%/>
    ---

<!-- * setReadMoreThreshold - Defines the length of an incoming bubble. 
If the incoming bubble has more chars, it will have a "read more" button which will open the article in a new window.
The available rage for the threshold is: 320 (default) to 640 chars.
`setReadMoreThreshold(320)`-->

## <U>Known Issues:</U>

- In case the "Ask an agent" checkbox is enabled in the console, 
<img alt='console-ask-agent' src='images/console-ask-agent.png' width='85%'/>    
some requests to the bot will display "Ask an agent" option that can be selected by pressing or by typing. Posting this option to the server will return an error and the request will be displayed with failed status. sequential requests for about 2-3 minutes after that will also get an "error" and will be marked as failed requests.
   
    <img alt='ask-an-agent-option' src='images/Ask-an-agent.png' width='55%'/> 
