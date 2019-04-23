When `onConfigurationFetched()` at the [Widget Listener](https://github.com/bold360ai/conversational_android_sdk/wiki/Search_Initialization#widgetlistener-nanorepwidgetlistener) is being called the configuration is ready and can be used:

__*Main SDK*__

```java
 getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, NRMainFragment.newInstance(), NRMainFragment.TAG)
                .addToBackStack(null)
                .commit();
```

__*Deep Linking*__

Using the next snipped, the user can open an article directly.

```java

Map<String, String> map = new HashMap<>();
        map.put("example", "122222");

        Fragment deepLinkFragment = DeepLinkFragment.newInstance(articleId, accountParams);

        deepLinkFragment.setArticleExtraData(map);

        getSupportFragmentManager()
              .beginTransaction()
              .replace(R.id.content_main, deepLinkFragment)
              .commit();
```