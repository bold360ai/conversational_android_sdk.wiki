# Like view

The like view type can be configured from the `"Feedback input"` field.
The relevent fields can be shown at the `NRConfiguration()` class.

Note: Currrently the SDK doesnt support icon changes.

__*Dislike Dialog configuration*__

___
The dislike dialog type can be configured from the `"Feedback submission"` field.

In order to change the design of the dialog on the `ViewsProvider` instance should be overriden.

`Create a custom Dislike Dialog Fragment`:

In order to create a custom DialogFragment, `NRCustomDislikeDialog()` is the basic DialogFragment abstract class that should be extanded.
The method `setConfiguration(DislikeConfiguration dislikeConfiguration)` must be overriden.
and the methods:

`setDislikeViewId(int layoutId)`: In order to set other layout to the fragment
`setDislikeViewsProducer(ViewIdsFactory.IDsProducer idProducer)`: in order to match the overridden layout componenets ids to the NanorepDislikeDialog ids

Bo

The `DislikeConfiguration` class contains the basic configuration of the DislikeDialog:
the defoalts of this object are set from the `NRConfiguration()` class.
Example:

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

__*Update channels by the user's feedback*__

___

There is an option to update the channels field after the user send feedback using `updateDislikeChanneling()` method, Example:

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
