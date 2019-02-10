## Change the bubble look dynamically on app side
Since we can override the remote/local bubbles viewHolders on app side, we can know when the data is binded and can do some manipulations over the UI.    
The idea is to track chat flow from the app and be able to provide configurations changes to the ViewHolders to change the UI.   

#### Following, we'll present an implementation suggestion that will help us achieve the following:
- Control the avatar display if and when.   
In the sample below, we define to present the avatar on the last bubble on the same bubble block (from the same source).
- Dynamic changes to the bubbles view according to binded data.   
like changing the text color in case of live chat, etc.


### The implementation
1. Create a tracking class that will get called when needed to provide the ViewHolders some data regarding what should be displayed and how.

    **On app side `DynamicBubbleBind` implementation.**   
    ```java
    public class DynamicBubbleBind {

        StatementScope lastScope;
        @ChatElement.Companion.ChatElementType
        int lastType;

        public BubbleData onBind(ContentChatElement element, int position, int total) {
            boolean displayAvatar = true;

            // decide when NOT to display the avatar. In this case we want to display the
            // avatar only on the last bubble of the same bubbles block
            if (position != total-1 && lastScope == element.getScope() && lastType == element.getType()) {
                displayAvatar = false;
            }

            lastType = element.getType();
            lastScope = element.getScope();

            return new BubbleData().displayAvatar(displayAvatar).textColor(element.getScope().isLive()? Color.RED:-1);
        }


        public static class BubbleData {
            boolean displayAvatar = false;
            int textColor = -1;

            public BubbleData displayAvatar(boolean display) {
                displayAvatar = display;
                return this;
            }

            public BubbleData textColor(int color) {
                textColor = color;
                return this;
            }

            public boolean displayAvatar() {
                return this.displayAvatar;
            }

            public int getTextColor(){
                return this.textColor;
            }
        }
    }
    ```

2. The app controls the ViewHolders since it can change the SDKs default ViewHolder implementations.

    **Implementing the ViewHolder**
    ```java
    public class MyRemoteViewHolder extends BubbleRemoteViewHolder {

        private final ImageView avatarImageView;
        private DynamicBubbleBind dynamicBubbleBind;

        public MyRemoteViewHolder(View view, ChatElementController controller, DynamicBubbleBind dynamicBubbleBind) {
                super(view, new RemoteResources(), controller);

                this.dynamicBubbleBind = dynamicBubbleBind;
                this.avatarImageView = itemView.findViewById(R.id.avatar_view_id);
        }

        @Override
        public void bind(@NonNull ChatElement element, int position, int totalCount) {
            super.bind(element, position, totalCount);

            ContentChatElement remoteChatElement = (ContentChatElement) element;

            DynamicBubbleBind.BubbleData bubbleData = dynamicBubbleBind.onBind(remoteChatElement, position, totalCount);

            if(bubbleData.displayAvatar()) {
                avatarImageView.setImageResource(remoteChatElement.getScope().isLive() ?
                        R.drawable.agentlive :
                        R.drawable.agentbot);
                avatarImageView.setVisibility(View.VISIBLE);
            } else {
                avatarImageView.setVisibility(View.INVISIBLE);
            }

            int color = bubbleData.getTextColor();
            if(color != -1){
                getBubbleText().setStyle(new StyleConfig(null, color, null), null);
            }
        }

        ...

    }
    ```

3. Passing the viewHolder to the SDK via extension of `ConversationViewsProvider`.   

    **On app side extending `ConversationViewsProvider` and overriding the ViewHolders getter methods**   

    We're passing an instance of `DynamicBubbleBind` to the ViewHolders, for later will be called by the ViewHolders.

    ```java
    DynamicBubbleBind dynamicBubbleBind = new DynamicBubbleBind();

    class MyConversationUiProvider extends ConversationViewsProvider {
        ...

        @Override
        public ChatElementViewHolder getRemoteBubbleViewHolder(View view, ChatElementController controller) {
            return new MyRemoteViewHolder(view, controller, dynamicBubbleBind);
        }

        @Override
        public ChatElementViewHolder getLocalBubbleViewHolder(View view, ChatElementController controller) {
            return new MyLocalViewHolder(view, controller, dynamicBubbleBind);
        }
        ...
    }
    ```
---
* Since the app can override the bubbles layout xml, it can change other views in the ViewHolders bind method, like accessing the textView and change the text color as in the sample above.   

* See samples for improved incoming bubble xml layout.   

