# NRChanneling

## General

1. `String getName()` : Returns the channel name that submitted at the console
2. `String getButtonText()` : Returns the Button Text that submitted at the console
3. `String getChannelDescription()`
4. `NRChannelingType getType()`
5. `String getThankYouMessage()` : Returns the ThankYouMessage that submitted at the console
6. `String getExtraData()`
7. `String getIconUrl()`: If a non-default icon submitted at the console, it's url will be returned here. else it returns null

```java
public enum NRChannelingType {
        PhoneNumber,
        OpenCustomURL,
        CustomScript,
        ContactForm,
        ChatForm
}

 @IntDef({ChannelCode.PHONE, ChannelCode.CHAT_FORM, ChannelCode.CONTACT_FORM})
    @interface ChannelCode {
        int PHONE = 5;
        int CHAT_FORM = 3;
        int CONTACT_FORM = 1;
    }
```

## Extensions of NRChanneling

### NRChannelingOpenCustomURL

___

1. `String getLinkUrl()`
2. `String getLinkTarget()`
3. `String getPopupSize()`

### NRChannelingCustomScript

___

1. `String getScriptContent()`

### NRChannelingPhoneNumber

___

1. `String getPhoneNumber()`
2. `String getCustomContent()`

### NRChannelingChatForm

___

1. `String getChatProvider()`
2. `String getAccountNum()`
3. `String getInitialiseStatus()`
4. `String getAgentSkill()`
5. `String getWaitTime()`

### NRChannelingContactForm

___

1. `String getContactForm()`
2. `String getTicketingInterface()`
3. `Boolean getShowInArticle()`
4. `String getThankYouMessage()`
