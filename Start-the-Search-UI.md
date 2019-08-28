When `onConfigurationFetched()` at the [Widget Listener](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization#widgetlistener-nanorepwidgetlistener) is being called the configuration is ready and can be used:

__*Start the Main Fragment with Labels mode*__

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

__*Start the Main Fragment with Faq's mode*__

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
                .replace(R.id.content_main_activity, ResultsFragment.newInstance(new SearchInjector() {
                     @Override
                     public SearchViewsProvider getUiProvider() {
                         return myViewsProvider;
                     }
                 }),  ResultsFragment.TAG)
                 .addToBackStack(null)
                 .commit();           
```



__*Deep Linking*__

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