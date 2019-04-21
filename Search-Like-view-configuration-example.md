## Nanorep controller example - Like View with Icons Only

```java

public class NRLikeViewIcons extends NRCustomLikeView {

    private ImageButton mLikeButton;
    private ImageButton mDislikeButton;
    private boolean mLikeSelection;

    public NRLikeViewIcons(Context context, SearchViewsProvider searchViewsProvider) {
        super(context);
        
        // inflate the layout
        if (searchViewsProvider != null) {
            LayoutInflater.from(context).inflate(searchViewsProvider.getLikeViewLayout(), this);
        } else {
            LayoutInflater.from(context).inflate(/* the layout of the customer */, this);
        }
    }

    @Override
    public void updateLikeButton(boolean isLike) {
        
        // To insure the views are reseted (clickable etc...)
        resetLikeView();

        // Change buttons design after clicking
        if (isLike) {
            mLikeButton.setImageDrawable( /*some drawable*/ );
            mLikeButton.setSelected(true);
        } else {
            mDislikeButton.setImageDrawable( /*some drawable*/ );
            mDislikeButton.setSelected(true);
        }
        
        // Disable buttons after clicking
        mDislikeButton.setEnabled(false);
        mLikeButton.setEnabled(false);
        
        mLikeSelection = isLike;
    }

    @Override
    public void resetLikeView() {
        mDislikeButton.setEnabled(true);
        mLikeButton.setEnabled(true);
    }

    @Override
    public void onViewAdded(View child) {
        super.onViewAdded(child);
        mLikeButton = findViewById(R.id. /*positiveButtonId*/);
        mDislikeButton = findViewById(R.id. /*positiveButtonId*/);

        mLikeButton.setImageDrawable(/*some drawable*/);
        mDislikeButton.setImageDrawable(/*some drawable*/);

        mLikeButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                sendSelection(true);
            }
        });
        mDislikeButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                sendSelection(false);
            }
        });
    }

    private void sendSelection(boolean selection) {
        mLikeSelection = selection;
        updateLikeButton(mLikeSelection);
        mListener.onLikeClicked(NRLikeViewIcons.this, null, mLikeSelection);
    }

    @Override
    public boolean getLikeSelection() {
        return mLikeSelection;
    }

    @Override
    public boolean shouldOpenDialog() {
        return Nanorep.getInstance().getNRConfiguration().getFeedbackDialogType() != NRConfiguration.NO_FEEDBACK_DIALOG_TYPE;
    }
}
```