## NRQueryResult

1. `String getId()`: Article Id.
2. `String getTitle()`: Article title.
3. `LikeState getLikeState()`: Like state.
4. `String getLikes()`: Amount of likes.
5. `String getBody()`: Article body in HTML format.
6. `List<`[NRChanneling](NRChanneling)`> getChanneling()`: An array of channels.

    ```java
    enum LikeState {
        notSelected,
        positive,
        negative
    }
    ```