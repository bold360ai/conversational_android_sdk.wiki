# Search Views provider

The propose of this class is to enable the SDK views to be overridden by the hosting app.
In order to supply the `views provider` to the SDK, the customer needs to implement the `FragmentInteraction` Interface, as presented at the **implementation example** [below](search_ViewsProvider#implementation-example).

## The available custom configurations are

## Views override options

### Search bar layout

`int getSearchBarLayout()`

### Dislike dialog view

`int getDislikeDialogLayout()`

`int getLikeViewLayout()`

### Channeling view

`int getChannelingLayout()`

`int getChannelItemLayout()`

### Article view

`int getArticleLayout()`

`int getArticleTitleLayout()`

### Menu's design

`int getMenuViewLayout()`

`int getMenuItemLayout()`

### Confirmation Dialog view

`int getConfirmationDialogsLayout()`

>Note: In order to change those views and continue using the SDK's controllers, one should use the same id's as shown at the next [examples](viewsProviderExamples).

### **Controllers override options**

`NRCustomDislikeDialog getDislikeDialog(DislikeConfiguration configuration)`

`NRCustomLikeView getLikeView(Context context)`

`NRCustomChannelView getChannelView(Context context)`

`NRCustomSuggestionsView getSuggestionsView(Context context)`

`NRCustomSearchBarView getSearchBarView(Context context)`

`NRCustomContentView getContentView (Context context)`

Note: The right way to create a custom controller is to extend the "NRCustom ..." classes, that provide the basic interface to be implemented.
Follow the next [example](viewsProviderControllerExample) as a reference.

### General controls

`boolean isSearchBarAlwaysOnTop()` - If returns false the label title will appear on all the the fragments but the main menu

`boolean showChannelConfirmationDialogs(NRChanneling channeling)`- If returns false Channel ConfirmationDialogs won't be shown

`boolean showFeedbackConfirmationDialogs()` - If returns false feedback confirmation dialogs won't be shown

### **Data Classes**

`ConfirmationDialogText getConfirmationDialogText (String kbLanguageCode)`- Set the confirmation dialogs texts

### Id's producer

`IDsProducer getDislikeIdsProducer()` - Its propose is to coordinate between the controller and the user's custom view.
>Note: It is used only on the dislike dialog controller for now.

## **Implementation Example**

At the hosting app's Activity:

```java

public class MainActivity extends AppCompatActivity implements FragmentInteraction {

...

SearchViewsProvider myViewsProvider = new SearchViewsProvider() {
            @Override
            public NRCustomDislikeDialog getDislikeDialog(DislikeConfiguration configuration) {
                return myDislikeDialog.newInstance(configuration, new ViewIdsFactory(getNegativeFeedbackDialogLayout(), getDislikeIdsProducer()));
            }

            @Override
            public int getNegativeFeedbackDialogLayout() {
                return R.layout.my_dislike_dialog;
            }

            @Override
            public ViewIdsFactory.IDsProducer getDislikeIdsProducer() {
                return new ViewIdsFactory.IDsProducer() {
                    @Override
                    public int getTitleId() {
                        return R.id.myDislikeTitle;
                    }

                    @Override
                    public int getFeedbackEditTextId() {
                        return R.id.myFeedbackEditText;
                    }

                    @Override
                    public int getRadioId() {
                        return R.id.myFeedback_radiogroup;
                    }

                    @Override
                    public int getCancelButtonId() {
                        return R.id.myCancelButton;
                    }

                    @Override
                    public int getSubmitButtonId() {
                        return R.id.myOkButton;
                    }

                    @Override
                    public int getFirstRadioButtonId() {
                        return R.id.myFeedback_radiobutton_first;
                    }

                    @Override
                    public int getSecondRadioButtonId() {
                        return R.id.myFeedback_radiobutton_second;
                    }
                };
            }
        };

...

 // From the FragmentInteraction interface
 @Override
    public SearchViewsProvider getSavedViewsProvider() {
        return myViewsProvider;
    }

...

}
```