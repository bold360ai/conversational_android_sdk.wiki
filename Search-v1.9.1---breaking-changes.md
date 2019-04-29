Changes on V1.9.1:
Constractors
1. NRMainFragment constractor
Old constractor

NRMainFragment.newInstance(new SearchInjector() {
                    @Override
                    public SearchViewsProvider getUiProvider() {
                        return myViewsProvider;
                    }
                }))
Has been replaced with the folowwing constractor:

NRMainFragment.newInstance()
2. DeepLink constractors:
Old constractors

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


Have been replaced with the single folowwing constractor:

Fragment deepLinkFragment = DeepLinkFragment.newInstance(articleId,accountParams);
Interface Implementation by the app
The app needs to implement the FragmentInteration interface, and supply the views provider to the SDK by the getSavedViewsProvider() method

public interface FragmentInteraction {
    SearchViewsProvider getSavedViewsProvider();
}