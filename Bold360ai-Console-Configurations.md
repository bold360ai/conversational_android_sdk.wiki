## Configure labels/categories for an account
At the Account's Bold360ai console:

### Labels Configuration

1. Go to "TouchPoints"
2. Select "Widgets"
3. Go to Floating Widget → "Personalize"
4. Select the relevant KnowledgeBase
5. Click on "Advanced"
6. Scroll Down to "Onload page script"
7. Insert a script(`Json Array`) by the next structure:

```javascript
[
   {
      "title": "First Label Name",
      "id": "label id",
      "context": "",
      "icon": "https://.../labelIcon.png"
    },
    {
      "title": "Second Label Name",
      "id": "label id",
      "context": "",
      "icon": "https://.../labelIcon.png"
    }
...
...
]
```
8. Click on Save Changes

### Context Categories Configuration

1. Go to "TouchPoints"
2. Select "Widgets"
3. Go to Floating Widget → "Personalize"
4. Select the relevant KnowledgeBase
5. Click on "Advanced"
6. Scroll Down to "Onload page script"
7. Insert a script(`Json Array`) by the next structure:

```javascript
[
   {
      "title": "First Label Name",
      "id": "",
      "context": "ContextKey:FirstContextValue",
      "icon": "https://.../labelIcon.png"
    },
    {
      "title": "Second Label Name",
      "id": "",
      "context": "ContextKey:SecondContextValue",
      "icon": "https://.../labelIcon.png"
    }
...
...
]
```

8. Click on Save Changes

## Configure FAQ's

1. At the Account's Bold360ai console:
2. Go to "TouchPoints"
3. Select "Widgets"
4. Go to Floating Widget → "Personalize"
5. Select the relevant KnowledgeBase
6. click on FAQ
7. Fill the fields as wanted
8. click on Save Changes