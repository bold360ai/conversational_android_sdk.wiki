## Using Labels

```java
Nanorep.getInstance().updateFaqList(String hexLabelId, String nrContext, boolean ignoreLabelContext, NRConnection.Listener listener)
```


## Channeling

```java
switch (channeling.getType()) {
            case OpenCustomURL:
            case ChatForm:
            case ContactForm:
                presentor = new NRWebContentChannelPresentor(nanoRep);
                break;
            case PhoneNumber:
                presentor = new NRPhoneChannelPresentor(context);
                break;
            case CustomScript:
                presentor = new NRCustomScriptChannelPresentor(context);
                break;
        }
```

## Build the url for presenting the web page for our form:

```java
Uri.Builder channelUri = new Uri.Builder();
        channelUri.scheme("http").authority("dev4.nanorep.com");
        String url = null;
        switch (mChanneling.getType()) {
            case ContactForm:
                channelUri.appendEncodedPath("sdk/mobile/contactform.html");
                channelUri.appendQueryParameter("account", mNanoRep.getAccountParams().getAccount());
                channelUri.appendQueryParameter("articleId", mChanneling.getQueryResult().getId());
                channelUri.appendQueryParameter("context", "null").appendQueryParameter("host", "my.nanorep.com");
                channelUri.appendQueryParameter("kb", mNanoRep.getAccountParams().getKnowledgeBase());
                channelUri.appendQueryParameter("text", mChanneling.getQueryResult().getTitle());
                channelUri.appendQueryParameter("contactFormId", ((NRChannelingContactForm)mChanneling).getContactForms());
                channelUri.appendQueryParameter("customCSS", ".CF_textFieldDiv%20%7B%20background%3A%20none%20!important%20%7D%0Alabel.fieldElement%20%7B%20background%3A%20none%20!important%20%7D%0Ainput%5Bname%3D%22submitbutton%22%5D%20%7B%20background%3A%20%2348af4a%20!important%20%7D\"");
                break;
            case ChatForm:
                channelUri.appendEncodedPath("sdk/mobile/chat.html");
                channelUri.appendQueryParameter("channel.chatProvider", ((NRChannelingChatForm) mChanneling).getChatProvider());
                channelUri.appendQueryParameter("channelUri.appendQueryParameter", ((NRChannelingChatForm) mChanneling).getAccountNum());
                channelUri.appendQueryParameter("channel.chatOptions.apiKey", "c774b56ff8a64cbba27743a8d4418b26");
                break;
            case OpenCustomURL:
                channelUri = null;
                url = ((NRChannelingOpenCustomURL)mChanneling).getLinkUrl();
                break;
        }
        mUrl = url == null ? channelUri.toString() : url;
```

## Report Channeling API:

if there is a session the engine will use it to  send "escalate" API, else the engine will use session-less channel reporting
```java
Nanorep.getInstance().reportChanneling(NRQueryResult nrQueryResult, NRChanneling channeling)
```


## Linked Articles
___

The engine parses the article's body (html) and prepare a link for linked article which looks like: `nanorep://id/23415323424`, so if you will load the html body into `WebView` and set the `WebViewClient` you will be able to inspect this request when the user will click on it, for reference:

```java
@Override
public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
    if (request.getUrl().getScheme().equals("nanorep")) {
        String linkedArticleId = request.getUrl().getLastPathSegment();
        return true;
    }
    return false;
}
```

Use the `linkedArticleId` value (23415323424) for presenting an article:

```java
fetchFAQAnswer(String answerId, final Integer answerHash, OnFAQAnswerFetchedListener onFAQAnswerFetchedListener)
```

## Show videos in conversation
___

There is an option to include videos to the conversation.
The way to do it is:

1. Go to the wanted video on youtube
2. Click on `"Share" -> "Embed"`
3. Click on `"Copy"`
4. clear all the parameters from the iFrame tag except the `"src"` parameter
5. Add the iFrame to the `source` of the article
6. save the article

For example, use the next source code at the console
(tap the source button and paste)

```XML
<h2><img alt="" src="https://mir-s3-cdn-cf.behance.net/project_modules/disp/98f67512129037.56d6fccde4698.png" style="width: 400px; height: 400px;" /></h2>

<h2><span style="color:#ff0000;">This is a test for videos from youtube</span></h2>

<p><span style="color:#0000ff;">A.I. and the Next Evolution of Customer Service:</span></p>

<p><iframe src="https://www.youtube.com/embed/iW7KFeNcYBg"></iframe></p>

<p><span style="color:#ff8c00;">The Power of Harmony Between Bots and Humans:</span></p>

<p><iframe src="https://www.youtube.com/embed/qzfNlcxKgHM"></iframe></p>

<p>Bold360: Smart Engagement for Digital World</p>

<p><iframe src="https://www.youtube.com/embed/a7qvOOIGj-o"></iframe></p>
```

NOTE: Currently there is a support for youtube only