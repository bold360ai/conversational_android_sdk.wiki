# Bold360ai Console Configurations

## Labels Configuration

1. Go to "Articles"
2. Click on the label icon <img alt='configure labels' src='images/console_configure_labels.png' width=50%/>
3. Click on "Create Label"

<img alt='configure labels' src='images/console_label_creation.png' width=50%/>

4. Add all the needed Label Data
5. click on save

> NOTE:  The Mobile SDK takes only the `Main Icon` as the Label Icon

## On Load Script Configurations

### On Load Script - Labels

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

### On Load Script - Categories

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

1. Go to "TouchPoints"
2. Select "Widgets"
3. Go to Floating Widget → "Personalize"
4. Select the relevant KnowledgeBase
5. click on FAQ
6. Fill the fields as wanted
7. click on Save Changes

<img alt='welcome article followed buy FAQs' src='images/console_configure_faqs.png' width=50%/>

## Add a Support Center configuration

1. Go to "TouchPoints"
2. Select "Support Center"

<img alt='welcome article followed buy FAQs' src='images/console_supportcenter_config.png' width=50%/>