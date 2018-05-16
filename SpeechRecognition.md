# Speech Recognition
With the speech recognition anabled, users can record the request they wish to past to the conversation agent instead of typing it.

In oredr to be able to use the SpeechRecognition feature the device should support recording capabilities and Speech recognition services should be available on the device.

Currently the devices default language will be used by the speech recognizer.

&nbsp;

## How to enable Speech Recognition feature
1. **__Permissions__**. Add the following permissions to the application manifest:
```xml
<uses-permission android:name=“android.permission.INTERNET” />

<uses-permission android:name=“android.permission.RECORD_AUDIO” />
```

2. **__Configurations__**. Speech recognition should be enabled on conversation settings.
One of the following options should be applied.
    - _<u>Console configuring</u>_. mark "Voice enabled" checkbox to enable it.   

        ![Conversation Settings](images/console_settings.png) 

    - _<u>App configuring</u>_. create ConversationSettings object, and enable speech recognition feature. Pass this object on conversation initialization.
        ```java
        ConversationSettings settings = new ConversationSettings().speechEnable(true)...
        NanoRep.initializeConversation(account, ... , settings);
        ```
        <sub>**Notice, App configuration has priority over console configuration.**</sub>


3. **__User Approval__**. On newer devices, with android M and above, the user will be asked to allow the application to record audio.   

    ![Allow Recording](images/allow-recording.png)

    >_Older devices need only the manifest permission._

&nbsp;   

**Once the above steps were taken, the conversation screen will appear with the recording icon on the user input component.**

 ![User input with Mic](images/user-input.png)

---
&nbsp;
 ## Additional information
 ### The UI Component
 On the SDK User input component, we're using `SendView` view. This view handles both the send and speech "buttons". The speech button is actually a `SpeecherImageView`, which has the capabilities of creating a speech recording session and listen to its events.
 On first press, the recording is starting, on second press it's stops.   
 The recording icon is configurable and can be changed. 
 - in xml:
    ```xml
    <com.nanorep.convesationui.views.SendView
        ...
        android:hint="@string/send"
        android:text="@string/send"
        app:enableSpeech="true"
        app:sendDrawable="@drawable/send_selector"
        app:speechDrawable="@drawable/speech_mic_selector"/>
    ```
    <sup>**Notice,** if property `app:enableSpeech` is set to false on the xml, the view wont enable the speech icon, and user won't be able to activate recording.</sup>

- In code: 
    ```java
    sendView.setImageResource(iconResId)
    ```

Once a recording session was created and the recorder is active, user is notofied with a recording message.

>Recording messages that appears on top of the input component, can be changed by the app. String resources with the defined ids should be created on the app strings.xml file. 
```xml
<string name="notify_recording">Recording..</string>
<string name="notify_preparing">Preparing..</string>
```

![Recording snack message](images/recording-msg.png)   

&nbsp;     

### Offline mode
Speech recognition feature is available while device is connected. To enable it while the device is offline, user should have installed language packages on his device.

![offline mode](images/installed-languages.png)  

>_Currently, conversation SDK does not support offline mode._