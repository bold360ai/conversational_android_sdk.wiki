# SDK provided UI initialization

The Search navigation can be preformed via `Labels` or `Categories`
- Labels are article groups that filters the articles regardless their context
- Categories are context filters

## Search variations

**The search SDK provides 4 UI variations**

1. **Labels/Categories** - This variation presents the predefined Labels/Categories that are located at the `On Load script`. 
* For more information about how to configure an `On Load Script` at the Bold360ai console, follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#On_Load_Script_Configurations).
2. **Support Center** - This variation enables navigation through `Labels Trees` (Labels with SubLabels). 
* For more information about how to configure the Labels at the Bold360ai console follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#Labels_Configuration). 
* For more information about how to configure a `Support Center` at the console follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#add-a-support-center-configuration).

3. **FAQs** - This is the basic variation of the Search SDK. It presents the faqs that are configured at the console.
* For more information about how to configure it at the Bold360ai console follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#configure-faqs).
4. **Deep Linking** - Present an article directly using its ID.

## Provided Fragments instances creation

The UI needs to be lunched only after the SDK has been initialized.
In order to know more about the SDK initializtion follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization).

When `onConfigurationFetched()` at the [Widget Listener](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization#widgetlistener-nanorepwidgetlistener) is being called the configuration is ready and can be used:

In order to initialize the SDK with one of the above varietions follow the next instractions:

### __*Main Fragment*__

This Fragment is relevent only for the labels/categories variation.

> **Note:** The `account params` must be set to `labelsMode` as explained [here](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Engine_Initialization#set-the-account-params-properties)

```java
getSupportFragmentManager()
    .beginTransaction()
    .replace(R.id.content_main, NRMainFragment.newInstance(), NRMainFragment.TAG)
    .addToBackStack(null)
    .commit();
```

With a custom SearchViewsProvider injection:

```java
getSupportFragmentManager()
    .beginTransaction()
    .replace(R.id.content_main_activity, NRMainFragment.newInstance(new SearchInjector() {
        @Override
        public SearchViewsProvider getUiProvider() {
          return myViewsProvider;
        }
     }), NRMainFragment.TAG)
    .addToBackStack(null)
    .commit();
```

### __*Results Fragment*__

This Fragment is relevent for two variations:

#### Support Center

```java

FAQDataSource supportCenterDataSource = new FAQDataSource();

        fragmentManager
                .beginTransaction()
                .replace(R.id.content_main_activity, ResultsFragment.newInstance(null, supportCenterDataSource, myViewsProvider),  ResultsFragment.TAG)
                .addToBackStack(null)
                .commit();

```

##### __`FAQDataSource`__

The activity pass an empty `FAQDataSource` object.
This object handles the support center navigation and saves the user's actions to the LRU cache.
Therefore, its the activity's reponsibility to clear the cache when the SDK exits using the next:
```java
supportCenterDataSource.onDestroy();
```

> **Note:** The `account params` must be set to `supportCenterMode` as explained [here](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Engine_Initialization#set-the-account-params-properties)


#### FAQs

```java
 getSupportFragmentManager()
          .beginTransaction()
          .replace(R.id.activity_content_main, ResultsFragment.newInstance(), ResultsFragment.TAG)
          .addToBackStack(null)
          .commit();
```

With a custom SearchViewsProvider injection:

```java
 getSupportFragmentManager()
        .beginTransaction()
        .replace(R.id.content_main_activity, ResultsFragment.newInstance(new SearchInjector() {
           @Override
           public SearchViewsProvider getUiProvider() {
             return myViewsProvider;
           }
         }), ResultsFragment.TAG)
         .addToBackStack(null)
         .commit();
```

### __*DeepLink fragment*__

This Fragment is used to present a specific article by its ID.

```java

 Map<String, String> articleExtraData = new HashMap<>();
 articleExtraData.put("example", "122222");

 Fragment deepLinkFragment = DeepLinkFragment
    .newInstance(articleId, nanorepInstance, new DeepLinkFragment.deepLinkingServicesProvider(){

      @Override
      public Nanorep.NanoRepWidgetListener getWidgetListener() {
        return null;
      }

      @Override
      public SearchViewsProvider getSearchViewsProvider() {
        return myViewsProvider;
      }
    });

 deepLinkFragment.setArticleExtraData(articleExtraData);

 getSupportFragmentManager()
    .beginTransaction()
    .replace(R.id.content_main, deepLinkFragment, articleId)
    .addToBackStack(null)
    .commit();
```
