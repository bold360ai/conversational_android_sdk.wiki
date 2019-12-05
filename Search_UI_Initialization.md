# SDK provided UI initialization

## SDK objects Definitions:

- Labels - article groups that filters the articles regardless their context
- Categories - context filters
- FAQs - KnowledgeBase articles

## Search variations

The search SDK provides 4 UI variations:

### 1. Labels/Categories

This variation presents the predefined Labels/Categories that are located at the `On Load script`

  |                  |                                                                                                                                                                                            |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| How to configure | The `On Load Script` is configured [at the Bold360ai console](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#On_Load_Script_Configurations) |
| How to implement | This variation is being preformed using the [MainFragment](#Main-Fragment)                                                                                                                 |
|                  |                                                                                                                                                                                            |

### **2. Support Center**

This variation enables navigation through `Labels Trees` (Labels with SubLabels).

|                  |                                                                                                                                                                                                                                                                                                                                                                                      |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| How to configure | Labels are configured at the at the [Bold360ai console](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#Labels_Configuration). Farther more, a [`Support Center` configuration](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#add-a-support-center-configuration) needs to be set also |
| How to implement | This variation is being preformed using the [Results Fragment](#Support-Center)                                                                                                                                                                                                                                                                                                      |
|                  |                                                                                                                                                                                                                                                                                                                                                                                      |

### **3. FAQs**

This is the basic variation of the Search SDK, it presents the faqs.

|                  |                                                                                                                                                        |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| How to configure | The faqs are [configured at the console](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#configure-faqs) |
| How to implement | This variation is being preformed using the [Results Fragment](#FAQs)                                                                                  |
|                  |                                                                                                                                                        |

> Note: If there is a defined [initial context](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Engine_Initialization#set-an-initial-context), the faqs would be filtered by it.

### 4. **Deep Linking** - Present an article directly using its ID.

|                  |                                                                                     |
|------------------|-------------------------------------------------------------------------------------|
| How to implement | This variation is being preformed using the [DeepLink Fragment](#DeepLink-fragment) |
|                  |                                                                                     |

## How to initialize the provided UI

Once WidgetListener:onConfigurationFetched is called, SDK has been [initialized](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Engine_Initialization) and the UI can be initialized and lunched.

In order to initialize the SDK with one of the above varietions follow the next instractions:

### <u>__*Main Fragment*__</u>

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

### <u>__*Results Fragment*__</u>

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

 __`FAQDataSource`__

The activity pass an empty `FAQDataSource` object.
This object handles the support center navigation and saves the user's actions to the LRU cache.
Therefore, its the activity's reponsibility to clear the cache when the SDK exits using the next:

```java
supportCenterDataSource.onDestroy();
```

> **Note:** The `account params` must be set to `supportCenterMode` as explained at the [account params properties](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Engine_Initialization#set-the-account-params-properties)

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

### <u>__*DeepLink fragment*__</u>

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
