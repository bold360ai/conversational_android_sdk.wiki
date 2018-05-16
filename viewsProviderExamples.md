## Nanorep views examples

### dislikeDialogLayout

```xml
<LinearLayout 
    ...>

    <Button
        android:id="@+id/cancelButton"
        ... />

    <TextView
        android:id="@+id/dislikeTitle"
        ... />

    <RadioGroup
        android:id="@+id/feedback_radiogroup"
        ... />

        <RadioButton
            android:id="@+id/feedback_radiobutton_first"
            ... />

        <RadioButton
            android:id="@+id/feedback_radiobutton_second"
            ... />

    </RadioGroup>

    <EditText
        android:id="@+id/feedbackEditText"
        ... />

    <Button
        android:id="@+id/okButton"
        .../>
</LinearLayout>
```

### likeViewLayout
```xml
<LinearLayout 
    ...>

    <TextView
        android:id="@+id/likeText"
        ... />

    <TextView
        android:id="@+id/likeButton"
        ... />

    <TextView
        android:id="@+id/dislikeButton"
        ... />
</LinearLayout>
```

### channelingLayout
```xml
<FrameLayout 
    ...>

    <android.support.v7.widget.RecyclerView
        android:id="@+id/channelingTabs"
        ... />

</FrameLayout>
```

### ChannelItemLayout
```xml
<LinearLayout 
    ...>

    <ImageView
        android:id="@+id/channelIcon"
        .../>

    <TextView
        android:id="@+id/channelName"
        ... />
</LinearLayout>
```

### 
```xml
<RelativeLayout 
    ...>

    <RelativeLayout
        android:id="@+id/layoutAnimated"
        ...>

        <LinearLayout
            android:id="@+id/answerLayout"
            ...>

            <FrameLayout
                android:id="@+id/content_container"
                ... />

            <LinearLayout
                android:id="@+id/like_container"
                ... />

            <LinearLayout
                android:id="@+id/channel_container"
                ... />

        </LinearLayout>

        <LinearLayout
            android:id="@+id/title_container"
            ... />
    </RelativeLayout>

    <LinearLayout
        android:id="@+id/layoutOpened"
        ... >

        <LinearLayout
            android:id="@+id/title_container_opened"
            ... />

        <FrameLayout
            android:id="@+id/content_container_opened"
            ... />

        <LinearLayout
            android:id="@+id/feedback_container_opened"
            ... >

            <LinearLayout
                android:id="@+id/like_container_opened"
                ... />

            <LinearLayout
                android:id="@+id/channel_container_opened"
                ... />

        </LinearLayout>
    </LinearLayout>
</RelativeLayout>
```

## ResultsViewLayout
```xml
<FrameLayout
    ...>

    <LinearLayout
        android:orientation="vertical"
        ... >

        <ProgressBar
            android:id="@+id/loading_view"
            ... />


        <TextView
            android:id="@+id/faqTitle"
            ... />

        <android.support.v7.widget.RecyclerView
            android:id="@+id/resultsListRecycler"
            ... />

    </LinearLayout>
</FrameLayout>

```

## LabelItemTitleView
```xml
<LinearLayout
    ...>

    <LinearLayout
        android:id="@+id/titleLayout"
        ... >

        <ImageView
            android:id="@+id/label_image"
            ... />

        <TextView
            android:id="@+id/titleTextView"
            ... />

        <ImageButton
            android:id="@+id/shareButton"
            ... />

        <ImageView
            android:id="@+id/unFoldButton"
            ... />
    </LinearLayout>
</LinearLayout>
```