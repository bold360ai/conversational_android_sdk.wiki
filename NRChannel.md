# NRChanneling

1. String getName()
2. String getButtonText()
3. String getChannelDescription()
4. NRChannelingType getType()
5. getExtraData()

```java
@IntDef({ChannelType.None, ChannelType.PhoneNumber, ChannelType.Chat, ChannelType.Ticket, ChannelType.URL})
    public @interface ChannelType {
        int None = 0;
        int Ticket = 1;
        int Chat = 3;
        int URL = 4;
        int PhoneNumber = 5;
    }
```

## Extensions of NRChanneling

### NRChannelingCustomScript

___

1. `String getScriptContent()`

### NRChannelingPhoneNumber

___

1. `String getPhoneNumber()`

### NRChannelingContactForm

___

1. `String getContactForms()`
