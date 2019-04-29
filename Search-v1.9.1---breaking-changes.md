Changes on V1.9.1:
# Constructors

1. NRMainFragment constructor

```java
NRMainFragment.newInstance(new SearchInjector() {
                    @Override
                    public SearchViewsProvider getUiProvider() {
                        return myViewsProvider;
                    }
                }))
```
**Has been replaced with the following constructor:**
```java
NRMainFragment.newInstance()
```

> The `SearchInjector` class has been deprecated

2. DeepLink constructors
```java
DeepLinkFragment.newInstance(articleId, nanorepInstance, new DeepLinkFragment.ServicesProvider(){

            @Override
            public Nanorep.NanoRepWidgetListener getWidgetListener() {
                return widgetListener;
            }

            @Override
            public SearchViewsProvider getSearchViewsProvider() {
                return myViewsProvider;
            }
        });


deepLinkFragment = DeepLinkFragment.newInstance(articleId, accountParams, myViewsProvider);
```

**Have been replaced with the single following constructor:**

```java
Fragment deepLinkFragment = DeepLinkFragment.newInstance(articleId,accountParams);
```

> The `ServicesProvider` class has been deprecated

# Interface Implementation by the app

**The app's Activity needs to implement the `FragmentInteraction` interface, and supply the views provider to the SDK by the `getSavedViewsProvider()` method**

```java
public interface FragmentInteraction {
    SearchViewsProvider getSavedViewsProvider();
}
```