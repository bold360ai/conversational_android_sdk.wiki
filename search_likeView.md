# Like view

The like view type can be configured from the `"Feedback input"` field.
The relevant fields can be shown at the `NRConfiguration()` class.

> Note: Currently the SDK doesn't support icon changes.

## Dislike Dialog configuration

The dislike dialog type can be configured from the `Feedback submission` field at the console.

In order to change the design of the dialog on the `ViewsProvider` instance should be overridden.

*`Create a custom Dislike Dialog Fragment:`*

In order to create a custom DialogFragment, `NRCustomDislikeDialog()` is the basic DialogFragment abstract class that should be extended.
The method `setConfiguration(DislikeConfiguration dislikeConfiguration)` must be overridden.
and the methods:

`setDislikeViewId(int layoutId)`: In order to set other layout to the fragment
`setDislikeViewsProducer(ViewIdsFactory.IDsProducer idProducer)`: in order to match the overridden layout components ids to the NanorepDislikeDialog ids

The `DislikeConfiguration` class contains the basic configuration of the DislikeDialog:
the default of this object is being set from the `NRConfiguration()` class.

**<u>Example:</u>**

```java
DislikeConfiguration configuration = new DislikeConfiguration(Nanorep.getInstance().getNRConfiguration()) {
            @Override
            public DislikeDialogListener getDislikeDialogListener() {
                return new DislikeDialogListener() {
                    @Override
                    public void onCancel() {

                    }

                    @Override
                    public void onDislike(NRLikeType type, String feedbackText) {

                    }
                };
            }

            @Override
            public String getTitle() {
                return "myDialogTitle";
            }

            @Override
            public int getFeedbackDialogType() {
                return Nanorep.getInstance().getNRConfiguration().getFeedbackDialogType();
            }

            @Override
            public String getFirstOptionText() {
                return "dislike radio button first option text";
            }

            @Override
            public String getSecondOptionText() {
                return "dislike radio button second option text";
            }

            @Override
            public String getSubmitButtonText() {
                return "dislike submit button text";
            }
        };
}
```

### Update channels by the user's feedback

There is an option to update the channels field after the user send feedback using `updateDislikeChanneling()`.

**<u>Example:</u>**

```java
Nanorep.getInstance().updateDislikeChanneling(articleId, false, new OnDataResponse<List<NRChanneling>>() {
            @Override
            public void onSuccess(List<NRChanneling> response) {
                NRArticleView view = getArticleView()
                    NRQueryResult fetchedResult = view.getResult().getFetchedResult();
                    for (NRChanneling channel : response) {
                        channel.setQueryResult(fetchedResult);
                    }
                }
                channelView.setVisibility(View.VISIBLE);
                channelView.setChanneling(response);
            }

            @Override
            public void onError(NRConnectionException error) {
                Log.e("updateChanneling", "error on updateChanneling: " + error.getData());
                channelView.setVisibility(View.GONE);
            }
        });
```
