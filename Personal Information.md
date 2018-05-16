## Personal Information

### Article example for balance

`The balance of your account ending with [[ACCOUNT.ID]] is [[ACCOUNT.CURRENCY]] {{getAccountBalance([[ACCOUNT.ID]],[[ACCOUNT.TYPE]])}} [[=ACCOUNT_OPTIONS]]`


### Init chat with `Balance` scenario

```java
    NRAccount account = new NRAccount();
    account.setAccount("ACCOUNT");
    account.setApiKey("API KEY");
    account.setKnowledgeBase("KNOWLEDGEBASE");
    account.setEntities(new String[]{"USER_ACCOUNTS", "BALANCE"});
```


Square brackets will trigger the missing entities listener:

```java
@Override
    public void onMissingEntities(StatementResponse response, NRConversationEngine.MissingEntitiesHandler handler) {
        NRConversationMissingEntities missingEntities = new NRConversationMissingEntities(response.getStatement());
        for (String missingEntity: response.getMissingEntities()) {
            Entity entity = new Entity(Entity.PERSISTENT, Entity.TEXT, "ACCOUNT", missingEntity, "1");
            
            missingEntities.addEntity(entity);
        }
        handler.onMissingEntitiesReady(missingEntities);
    }

    @Override
    public void handlePersonalInformation(String methodName, NRPrivateInfo privateInfo) {
        Log.d("Test", methodName);
    }
```

![](personalInfo.png)