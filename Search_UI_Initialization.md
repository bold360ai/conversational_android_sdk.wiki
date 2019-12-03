# Default UI initialization

## Search variations

The search SDK has 4 default UI variations.

1. Labels/Categories
2. Support Center
3. FAQs
4. Deep Linking

## Search UI default Fragments

In order to initialize the SDK with one of those varietions follow the next instractions:

1. _Main fragment_ - Relevant for labels/categories supported accounts. In order to configure it at the Bold360ai console please follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#configure-labelscategories-for-an-account)

2. _FAQ's fragment ("Results Fragment")_ - Present faq's.  In order to configure it at the Bold360ai console please follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Bold360ai-Console-Configurations#configure-faqs)

3. _DeepLink fragment_ - Present a specific article by its ID.

The ui needs to be lunched only after the SDK has been initialized.
In order to know more about the SDK initializtion please follow the next [link](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization).

When `onConfigurationFetched()` at the [Widget Listener](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization#widgetlistener-nanorepwidgetlistener) is being called the configuration is ready and can be used:

__*Start with labels/categories mode*__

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

__*Start with Faq's mode*__

```java
 getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, ResultsFragment.newInstance(), NRMainFragment.TAG)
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
                 }),  ResultsFragment.TAG)
                 .addToBackStack(null)
                 .commit();           
```



__*Open a Deep Link article*__

Using the next snipped, the user can open an article directly.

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