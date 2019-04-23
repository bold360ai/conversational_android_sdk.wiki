# Start the Nanorep UI:
___
When `onConfigurationFetched()` is being called the configuration is ready and can be used:

```java
 getSupportFragmentManager()
                .beginTransaction()
                .replace(R.id.content_main, NRMainFragment.newInstance(), NRMainFragment.TAG)
                .addToBackStack(null)
                .commit();
```

__*Deep Linking*__
___
Using the next snipped, the user can open an article directly.

```java

Map<String, String> map = new HashMap<>();
        map.put("example", "122222");

        Fragment deepLinkFragment = DeepLinkFragment.newInstance(articleId, accountParams);

        deepLinkFragment.setArticleExtraData(map);

        getSupportFragmentManager()
              .beginTransaction()
              .replace(R.id.content_main, deepLinkFragment)
              .addToBackStack(null)
              .commit();
```